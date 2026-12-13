**Bottom line:** AutoGRASP is a host-level OT hardening and installation tool, not a container-platform control. It still affects us in three ways: the mandate for new OT installations may cover our runtime nodes, it doesn't fit immutable K8s node lifecycles well, and our FOTIS threat models should reference it.

**What was announced**
- A semi-automated tool for OT Security installation (config, security controls, system hardening) of new OT systems, for both supplier and Tetra Pak systems.
- It's available globally in Software Center from today, 25 Nov. Software Center suggests an operator-run tool for Windows endpoints, which I can't confirm from the email.
- The installation manual TeM-3342621-0121 has been updated. All new installations should use AutoGRASP. FOTIS owns it and provides hypercare, and the old manual process stays allowed during a transition period.

**Impact on our containerized runtime work**
- **Scope risk:** The rule that all new installations use AutoGRASP could cover K8s-in-OT nodes, Podman hosts, the site OCI registry host, the approval service and the OT-side RabbitMQ nodes. If it doesn't support those Linux/VKS hosts, we need a documented equivalent mapped to the same controls, such as CIS benchmarks or OpenSCAP, approved by FOTIS.
- **Immutable nodes vs install-time hardening:** VKS (and OpenShift) node pools get rebuilt on every upgrade or scale event, which wipes per-host semi-manual hardening. For K8s, the controls belong in the node image or cluster class (or MachineConfig on OpenShift). Podman/Quadlet hosts are mutable, so AutoGRASP could fit there.
- **Conflict testing:** Hardening profiles often break container runtimes, for example by disabling IP forwarding, changing firewall rules, enforcing SELinux or tightening kernel parameters. Validate on a reference node before the golden path says "AutoGRASP + K8s/Podman".
- **Threat models (CI/CD for OT, Message Federation):** FOTIS reviews both. Update the host-hardening control references to the new TeM revision before final review, or reviewers will flag it.
- **Supplier systems:** AutoGRASP hardens the host only. Image signing, scanning, SBOMs and registry gating in our pipeline stay necessary for supplier-delivered containers.
- **Platform operating model:** Add a line for who runs AutoGRASP or the equivalent baseline on OT runtime nodes (platform team or site OT) to the IBE/GIM proposal.

**Questions to put to FOTIS**
1. Are Linux K8s and Podman hosts in scope? Is there a supported equivalent path for immutable or image-based nodes?
2. Is there a headless/CLI mode or a machine-readable control baseline we can put into IaC or the pipeline?
3. What is the compliance evidence format (report, attestation) that our OT approver gate should check?

**Actions**
- Read the updated TeM section on hardening scope.
- Send FOTIS the three questions (they asked for feedback).
- Update the control references in both threat models.
- Add a host-baseline section to the golden path.
- Add a responsibility line to the platform proposal.

Note: AutoGRASP is internal to Tetra Pak, so this assessment rests only on the email. Scope details need confirming against the TeM manual.

Want me to draft the questions email to FOTIS?


Subject: RE: Release of AutoGRASP

Hi Mikael,

Thanks for sharing, this is relevant for us. A quick take on how it connects to our work:

- Converto: the OT-side hosts we run (incl. RabbitMQ nodes) may need to follow the AutoGRASP hardening baseline for new installations.
- CI/CD for OT: the Kubernetes and Podman hosts, plus the site registry, are new OT installations, so we need to check whether AutoGRASP covers them and how it fits with nodes that get rebuilt on upgrades.
- Message Federation IT-OT: we'll reference AutoGRASP and the updated installation manual in the threat model and risk assessment.

We'll highlight this and discuss it with the FOTIS team to confirm scope and how it applies to containerized runtimes.

Best regards,


------------------

Hi all,

Quick summary before we come back with a proposal:

Clear: SSO access works. The initial scan ran on Ahtisam's temporary agent, and our team will install and maintain our own agent for ongoing scans. Today's abort came from the shared queue, not from P2 Planning.

Open: whether one agent can reach all five systems (Converto, P2, P2 Planning, CMD, VeriPlant) across network zones, whether a Kubernetes agent is acceptable or a Linux/Docker VM is preferred, long-term ownership (patching, monitoring), and scan rules and credential handling for the test environments.

Next: Dharti and I review the guides, check network reachability and share a short hosting proposal by [day]. We'll align with Jason and Hampus first, then install the agent and send Ahtisam the details.

Br,
Alaa

---------------------

## Diagnosis: 198.19.13.65 most likely comes from a second Grafana

**The IP can't come from routing.** In `dial tcp 198.19.13.65:9090`, the address is the one Grafana picked before the packet reached Antrea or kube-proxy DNAT. So it came from that process's own name lookup (`/etc/hosts`, the resolv.conf search path or a CoreDNS answer), or a different Grafana process sent the alert. Routing and Service recreation can only explain why the IP fails. They can't explain how Grafana got it.

**Most likely: a second Grafana is evaluating the rules.** Your prod Grafana UI shows the rules as green, because the UI shows the state of the Grafana instance serving it. Meanwhile all 8 rules switched to Error in the same evaluation, and no current object holds that IP. A second Grafana fits all of this. It could be a Grafana container left running after the containerd failures and worker replacement, an orphaned worker VM, or a Grafana in another cluster with the same `root_url` and Teams Workflow URL.

**Second most likely: a CoreDNS replica with a stale cache.** If one replica stopped receiving Service updates after the incident, it could keep answering with an old IP.

**Least likely: DNS caching in Grafana.** Go's resolver doesn't cache. Reused keep-alive connections would fail with read or EOF errors, not `dial tcp`.

Run the checks in this order:

### 1. Did prod Grafana send the 21:54 alert at all?
```bash
NS=<obs-ns>; BAD=198.19.13.65; G=http://converto.gm.rs.tetrapak.com:3000/grafana
curl -s -H "Authorization: Bearer $SA_TOKEN" \
  "$G/api/alertmanager/grafana/api/v2/alerts?filter=alertname%3DDatasourceError" \
  | jq '.[] | {rule:.labels.rulename, startsAt, updatedAt, err:.annotations.Error}'
kubectl -n $NS logs -l app.kubernetes.io/name=grafana -c grafana --since=3h --prefix \
  | grep 'logger=ngalert' | grep -Ei "$BAD|notif|error"
kubectl -n $NS exec deploy/grafana -c grafana -- grep -A6 '^\[unified_alerting\]' /etc/grafana/grafana.ini  # ha_peers?
```
- **Empty Alertmanager list and no errors in the logs** while Teams shows FIRING:8 → prod Grafana did not send it.
- **More than one replica and no `ha_peers`** → each replica sends its own notifications.

### 2. Is any prod-rsgm node sending traffic to that IP?
VKS enforces Pod Security Admission, so run this from a namespace labelled `pod-security.kubernetes.io/enforce=privileged`.
```bash
IMG=<harbor>/nicolaka/netshoot:v0.13
for n in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  kubectl debug node/$n -q -i --profile=sysadmin --image=$IMG -- \
    timeout 600 tcpdump -nni any -c 5 "dst host $BAD and tcp port 9090" > cap-$n.txt 2>&1 &
done; wait; grep -H ' IP ' cap-*.txt
# for any source IP found:
kubectl get pods -A -o wide --field-selector status.podIP=<src>
# on that node, look for a Grafana process the API doesn't know about:
crictl ps -a | grep -i grafana; ps -eo pid,lstart,cmd | grep '[g]rafana'
```
Afterwards, delete the leftover `node-debugger-*` pods.
- **The source is the current Grafana pod** → the lookup inside that pod is the problem. Go to step 3.
- **The source IP matches no pod in the API** → a Grafana container containerd lost track of is still running on that node.
- **No packets on any node for 10 minutes while Teams keeps firing** → the sender is outside this cluster. Go to step 4.

### 3. Name lookup inside the real Grafana pod
```bash
POD=$(kubectl -n $NS get pod -l app.kubernetes.io/name=grafana -o jsonpath='{.items[0].metadata.name}')
kubectl -n $NS exec $POD -c grafana -- sh -c 'cat /etc/resolv.conf /etc/hosts; env | grep -i _proxy'
CDNS=$(kubectl -n kube-system get pod -l k8s-app=kube-dns -o jsonpath='{.items[*].status.podIP}')
kubectl -n $NS debug -q -it $POD --image=$IMG --target=grafana --env="CDNS=$CDNS" --env="NS=$NS" -- bash
# inside the debug container:
for ip in $CDNS; do echo "== $ip"; for i in $(seq 100); do
  dig +short @$ip prometheus-service.$NS.svc.cluster.local; done | sort | uniq -c; done
for d in $(awk '/^search/{$1="";print}' /etc/resolv.conf); do
  printf '%-40s %s\n' "$d" "$(dig +short prometheus-service.$d)"; done
```
Then check CoreDNS itself:
```bash
kubectl -n kube-system logs -l k8s-app=kube-dns --since=72h --prefix | grep -Ei 'reflector|watch|failed to list'
kubectl -n kube-system get ds | grep -i node-local
```

### 4. A Grafana outside the cluster, or an orphaned VM
```bash
for c in $(kubectl config get-contexts -o name); do echo "== $c"
  kubectl --context $c get svc -A -o wide 2>/dev/null | grep -F "$BAD"
  kubectl --context $c get pods -A -o wide 2>/dev/null | grep -i grafana; done
git -C <gitops-repo> grep -nE 'converto\.gm\.rs\.tetrapak\.com:3000|logic\.azure\.com|powerplatform\.com'
kubectl --context <supervisor> -n <vsphere-ns> get machines -o custom-columns=M:.metadata.name,NODE:.status.nodeRef.name
govc find / -type m -name 'prod-rsgm-*'   # any powered-on VM not backing a Machine = orphan
```
**The test that settles it:** create a second Teams Workflow and point prod Grafana's contact point at it. Anything that still arrives on the old Workflow comes from another sender.

### 5. Was 198.19.13.65 ever a Service IP? (checked, not assumed)
Query kube-state-metrics:
```promql
max by (namespace, service, uid) (last_over_time(kube_service_info{cluster_ip="198.19.13.65"}[30d]))
max by (cluster_ip, uid) (last_over_time(kube_service_info{service="prometheus-service"}[30d]))
```
If the Prometheus data volume was recreated on 1 Dec, this only covers the time since then. In that case, check a Velero backup from before 1 Dec:
```bash
velero backup download <pre-1-dec> -o pre.tgz && mkdir pre && tar -xzf pre.tgz -C pre
grep -rl '198.19.13.65' pre/resources/services/
```
In Loki, see which IPs Grafana has been dialling over time, and which pod logged each one:
```logql
sum by (pod, ip) (count_over_time({container="grafana"} |= "dial tcp" | regexp `dial tcp (?P<ip>[0-9.]+):9090` [1h]))
```
If the `pod` label isn't the current Grafana pod, you've found the leftover container: the log collector is still reading its log file.

### How to read the results

| Finding | Conclusion |
|---|---|
| Prod Grafana logs clean, Teams still fires | Another Grafana is sending the alerts |
| Captured source IP not in the API | Leftover Grafana container on that node |
| No packets on any node | Orphaned VM, or another cluster sharing 198.18.0.0/15 |
| One CoreDNS replica answers `$BAD` | That replica has stale data: delete the pod |
| A search-domain lookup returns `$BAD` | The name is leaking through a search domain |
| kube-state-metrics or Velero shows `$BAD` = old `prometheus-service` | Stale state from before the recreate, now confirmed |

**Why the errors switch between timeout and "no route to host":** no Service rules exist for that IP, so the packet goes out through `antrea-gw0` and the node's default route. 198.18.0.0/15 is a benchmarking range that isn't routed upstream. A router either drops the packet (timeout) or sends back an ICMP unreachable ("no route to host"). That pattern points to an IP with nothing behind it, not to an unstable Prometheus.

### About the `KeepLast` change
- **It also works as a test.** A leftover or off-cluster Grafana keeps its old rule files and won't pick up the change. If DatasourceError alerts keep arriving after the rollout, the sender isn't your current Grafana.
- **It can hide a real outage.** If Prometheus really goes down, `KeepLast` freezes every rule in its last state without telling anyone. Keep one separate "Prometheus unreachable from Grafana" check that runs from outside the stack.
- **Check your version.** `KeepLast` is newer than `Alerting`/`Error`/`OK`. Make sure your Grafana version accepts it, or the provisioning file will be rejected.


--------------------------------------

Now the implementation plan rows.

I've rebuilt the technical requirements as v3, mapped them to the v5 risks and your updated roadmap, and added a draft implementation plan in the same sheet: [CI/CD for OT – Technical Requirements v3 & Implementation Plan](https://claude.ai/artifact/3XTgfBT5CzJg89cz16Yi9r). The v2 requirements sheet is left as it was.

**What's in it**
- **Technical Requirements:** 31 requirements (TR 001–031), each with a pass/fail check, roadmap phase, risks, owner and area. Phase 1 has 10, phase 2 has 7, phase 3 has 7, phase 4 has 5, and 2 cover the reusable pattern and pilot validation across all phases.
- **Implementation Plan:** 23 work packages and 4 phase gates over about 28 weeks. Each has what to do, which requirements it delivers, owner, dependencies, a "done when" check and a status dropdown.
- **Risk Traceability:** all 40 risks with score, roadmap phase, requirements and plan steps. Every risk is covered by at least one requirement, and every requirement is in at least one plan step.
- **v2 to v3 Mapping:** where each old requirement went, plus the 5 new ones (TR 001, 004, 005, 011, 028).

**How it fits what we've already built**
- The requirements are written against the current setup: the shared Jenkins library, the signed release tag (`ot-release-YYYY.MM.N` on master), and the two Harbor accounts (pull-only for shared-services, push for the service project).
- Signing has two stages in TR 006. For now, the cosign key and password sit in Jenkins credentials, used only on the sign agent. The target is a key that can't be exported (KMS, HSM or Vault Transit); moving to it is step 2.4.
- The two risks your roadmap spreads over phases 2–4 (R-037 telemetry tampering and R-042 evidence deletion) are split the same way: TR 016 in phase 2, TR 024 in phase 3, TR 029 in phase 4.
- Step 1.2 (roll out the release pipeline) is set to "In progress" because the library draft exists. Everything else is "Not started".

**Things I assumed that you should check**
- **Week numbers** are my estimate, counted from kick-off. They aren't based on anyone's capacity.
- **Pilot scope** in step 0.2 is machine-asset-api-service, one Kubernetes site and one Podman host.
- **Owners** are role names taken from the risk register, not named people.

Step 0.3 lists four decisions that need closing before Phase 1 can finish:
- the signing key target;
- the OT identity provider for the Site Approval Service;
- for Podman, a custom deploy agent or Flight Control;
- for Kubernetes admission control, Kyverno or OPA.

Want me to put this on a Whiteboard?

----------------------------------

Here's a short version you can post as a comment for DIP and use as the agenda for the joint session:

---

**Where we agree**
- OT starts every connection; nothing pushes in from IT.
- Every change has a pull request, a reviewer and a change ID.
- Only digest-pinned images are deployed, and the host verifies their signatures.

**Proposed split**
- **CI/CD for OT pattern:** releasing the Siemens Edge app. That covers build, scan, sign, Trusted Registries, site approval, and the host pulling and verifying.
- **DIP:** preparing the VM host (OS, container runtime, image trust policy, SELinux, firewall, deploy agent, keys), using their own tools.

**To align on**
1. One path for releases: signed OCI artifacts through Trusted Registries, with no separate Git sync or second Harbor.
2. One OT approver per site approves each release; a signed Git merge alone isn't enough.
3. Pull only: no reverse SSH tunnel.
4. Signing keys on hardware, not as files on laptops.
5. Secrets fetched per host from Delinea, never stored in the repo.
6. Audit events sent off-host to the SIEM.

**Questions for DIP**
1. Podman or Docker on the VM?
2. Is the app delivered as standard container images plus a compose file, or as a Siemens Edge package? Is Siemens Industrial Edge Management used to deploy it?
3. Build with our Jenkins library or with Azure DevOps? Either works if the output is a signed image with attestations.
4. Can your VM site be the pilot host for the Podman runtime in Phase 1?

---

Hi Roman,

Thanks a lot for sharing the proposal, and for the good discussion in our requirements sync. It's a well-thought-through piece of work, and it fits the CI/CD for OT reference pattern nicely. Your Siemens Edge app on a VM maps directly to our single-host runtime (Runtime B).

I've summarised how I see the alignment below, as a base for a short joint session:

**Where we agree**
- OT starts every connection; nothing pushes in from IT.
- Every change has a pull request, a reviewer and a change ID.
- Only digest-pinned images are deployed, and the host verifies their signatures.

**Proposed split**
- CI/CD for OT pattern: releasing the Siemens Edge app (build, scan, sign, Trusted Registries, site approval, the host pulls and verifies).
- DIP: preparing the VM host (OS, container runtime, image trust policy, SELinux, firewall, deploy agent, keys), using your own tools.

**To align on**
1. One path for releases: signed OCI artifacts through Trusted Registries, with no separate Git sync or second Harbor.
2. One OT approver per site approves each release; a signed Git merge alone isn't enough.
3. Pull only: no reverse SSH tunnel.
4. Signing keys on hardware, not as files on laptops.
5. Secrets fetched per host from Delinea, never stored in the repo.
6. Audit events sent off-host to the SIEM.

**A few questions from my side**
1. Podman or Docker on the VM?
2. Is the app delivered as standard container images plus a compose file, or as a Siemens Edge package? Is Siemens Industrial Edge Management used to deploy it?
3. Build with our Jenkins library or with Azure DevOps? Either works if the output is a signed image with attestations.
4. Could your VM site be the pilot host for the Podman runtime in Phase 1?

Happy to set up a short session to go through these together. Just let me know what time suits you and the team.

Thanks again!
Alaa
---------------

**Converto's move to Delinea in brief**

- **Today:** each site's secrets sit in values.yaml files stored in PasswordState. An engineer downloads them and applies them by hand with Helm into secrets-ns, and SecretExport/SecretImport copy them into the app namespaces. Values pass through laptops as plaintext, rotation is manual, and several values are probably the same at every site.
- **Target:** Delinea holds one secret per credential, in a folder per site and environment. Git holds only references, through the new version of k8s-secrets-helm-chart. ESO on each VKS cluster pulls the values into the app namespaces, and Reloader restarts pods when a value changes. Delinea rotates the database and broker passwords. secretgen, secrets-ns and PasswordState are retired.
- **Migration:** one site at a time, non-production first. ESO first writes copies alongside the current secrets so you can compare them, then you switch over. Keep PasswordState read-only until every site has run on ESO for a while.

**Delinea API access**

The main risk is the integration credential your team was given. It must not become one shared login used by ESO, Jenkins and deploy-tool. Then one leak exposes everything, you can't tell from the audit log who did what, and you can't revoke one consumer without breaking the others. Treat that credential as a setup or admin credential: use it to create one identity per consumer, then rotate it. Never put it in a cluster, a pipeline or on a laptop.

| Consumer | Identity | Rights in Delinea | Where the credential lives | Rotation |
| --- | --- | --- | --- | --- |
| ESO (each VKS cluster) | One API-only account per site and environment | Read only, on that site and environment's folder | Kubernetes Secret in `external-secrets`, readable only by ESO's service account; locked to the cluster's outgoing IP addresses | Pipeline, on policy and at once if exposed |
| Jenkins | Its own API-only account, only if a job truly needs Delinea | Read only, on a separate CI folder (registry push, Git tokens) and never the site folders | Jenkins credentials, limited to the jobs that use it; fetched at run time, masked, never written to the workspace | Pipeline, on policy |
| deploy-tool (engineer machines) | Each engineer's own Delinea login (SSO and MFA), never a service account | Each person's own permissions | Nothing stored: a short-lived session at most | Not needed: it ends with the session |

The rules behind the table:
- **Reading and writing are separate.** Runtime consumers only read. Writes go through people's own logins or a dedicated admin pipeline.
- **deploy-tool should stop handling secret values.** Once ESO is in place, the tool only deploys references, so no laptop holds a site's values any more. This also removes the plaintext-copy rows from the inventory.
- **Jenkins probably doesn't need site secrets at all,** because ESO delivers them inside the cluster. Check every Jenkins job that reads them today and remove the access.
- **Restrict every account by source address.** If Tetra Pak runs the Delinea Platform, note that its login policies don't cover service accounts that authenticate by client credentials. To limit service users by IP address, use the tenant-wide WAF allowlist. For Secret Server API calls, you can also set IP restrictions on the service user's Secret Server account.
- **Audit per account.** Send Delinea's audit log to the SIEM. Alert on refused access, logins from unexpected addresses and failed logins. One account per consumer is what makes these alerts point at someone.

Two questions to answer before setting this up:
- Which Delinea product does Tetra Pak run (Secret Server on-premises, Secret Server Cloud, or the Delinea Platform)? That decides the account type and how address restrictions are set.
- Did the team get an admin-level or a read-only credential? If admin, it needs to come out of daily use first.

-------------

I'll add the Delinea API access credentials to the existing inventory workbook rather than start a third file. They are the team's integration credential plus the per-consumer accounts from the target design, marked Planned.

I've added the Delinea API access credentials to the existing inventory workbook instead of starting a third file: [P2 Security Inventory and Tracker](https://claude.ai/artifact/BJqJ7Bb1fT2CcGFFRxzrYZ). The Inventory tab now has 43 credentials, six of them new Delinea rows (X-01 to X-06), and I checked that the formulas calculate.

| ID | Credential | Status | Priority |
| --- | --- | --- | --- |
| X-01 | Team integration credential (the one your team was given) | Found | High |
| X-02 | ESO reader account, one per site and environment | Planned | Medium |
| X-03 | Jenkins API account, only if a job still needs Delinea | Planned | Medium |
| X-04 | Engineers' own logins for deploy-tool, nothing stored | Planned | Low |
| X-05 | Admin pipeline account, the only machine account that can write | Planned | Medium |
| X-06 | Privileged accounts Delinea uses to rotate the database and broker passwords | Planned | Low |

- **X-01 is the only Delinea row that is high priority.** It is shared by the team, and we don't yet know where it's kept or whether it has admin rights. Its notes say to use it only to set up X-02 to X-05 and then rotate it.
- **Two new values were needed.** Status now has "Planned" for accounts the Delinea design adds but that don't exist yet. Protection has "Not stored", which counts as low priority, for the engineers' own logins.
- **The other tabs reflect the new rows.** The Summary tab counts Planned rows separately, and its notes explain both new values.
