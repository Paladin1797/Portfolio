
<body>
  <h1>👋 Hello, I'm Ram</h1>
  <p><b>Network Engineer | SD-WAN · Network Security · Automation · Cloud Networking</b></p>
<p>I design, build and automate enterprise networks: campus and SD-WAN, network access
control, firewalls, wireless and AWS cloud networking. My focus is secure, resilient
infrastructure that's automated wherever possible with Python, Ansible and Terraform.</p>
<p>Outside work, I run a self-built Proxmox lab (dual Xeon, 256 GB RAM) for multi-vendor testing, and I publish research on hybrid-cloud SD-WAN routing and security (IEEE, Springer). I'm interested in low-latency networking, edge compute and wireless for real-time applications.</p>

  <h2>🛠️ Projects</h2>

<h3>1. Enterprise Network & Security Home Lab (Proxmox)</h3>
<p>
  Self-built virtualization server hosting a multi-vendor enterprise lab for SD-WAN, network
  access control, firewalling and wireless, used for hands-on testing and research.
</p>
<ul>
  <li><b>Hardware (custom build):</b> Dual Intel Xeon (44 cores), 256 GB RAM, 4 TB SSD,
      4-port 1 GbE NIC, Huananzhi dual-socket motherboard</li>
  <li><b>Hypervisor:</b> Started on VMware ESXi; migrated to Proxmox VE because of licensing
      limits on full vCPU allocation</li>
  <li><b>Cisco Catalyst SD-WAN:</b> Full controller stack (vManage, vBond, vSmart) with
      edge onboarding</li>
  <li><b>Cisco ISE:</b> Single-node deployment for network access control</li>
  <li><b>Fortinet FortiGate:</b> Virtual firewall in the traffic path (passthrough policy)</li>
  <li><b>Cisco Catalyst 9800-CL WLC:</b> Wireless controller deployment and GUI-based configuration</li>
  <li><b>Key decisions:</b> Sizing CPU and RAM for each virtual appliance, separating management
      and data networks across the NIC ports, and choosing the platform under licensing limits</li>
</ul>
<h3>2. Collapsed-Core Campus Network with Internet Access & Automation (EVE-NG)</h3>
<p>
  End-to-end campus network built in EVE-NG, routed out to the real internet and managed
  with Python and Ansible.
</p>
<ul>
  <li><b>Topology:</b> End hosts (VPCS) → Cisco IOS L2 access switches → Cisco IOS L3 core
      switch (collapsed core/distribution) → Cisco IOS edge router → EVE-NG cloud bridge
      (Network 0) → home router → ISP</li>
  <li><b>End-to-end reachability:</b> Hosts resolve and reach <code>google.com</code> using
      public DNS, verifying routing, the default route and NAT along the path</li>
  <li><b>Python automation:</b> Script that SSHes from my local machine directly into the
      lab devices for configuration and verification</li>
  <li><b>Ansible:</b> Playbook that pushes syslog server configuration to all access switches</li>
  <li><b>Key takeaways:</b> Bridging an emulated lab to the physical network, building the
      management path for automation, and making the same change consistently across many switches</li>
</ul>

<h3>3. AWS Cloud Network Infrastructure via CI/CD</h3>
<p>
  Infrastructure-as-code deployment of a production-style AWS network, automated through a
  GitHub Actions pipeline.
</p>
<ul>
  <li>Multi-subnet VPC (public and private) with Internet Gateway, NAT Gateway and route tables</li>
  <li>Provisioned with <b>Terraform</b>; plan and apply run automatically on push through
      <b>GitHub Actions</b></li>
  <li>Credentials kept in GitHub Actions secrets, never in the repo</li>
</ul>

<h3>4. Cisco Meraki Device Onboarding</h3>
<ul>
<li>Claimed and onboarded Cisco Meraki MX64, MX67, MX85 and MX95 security appliances through the Meraki Dashboard</li>
<li>Configured guest network access: a shared low-cost guest Wi-Fi option and a dedicated guest Wi-Fi option</li>
</ul>

<h2>📄 Research & Publications</h2>
<ul>
  <li>End-to-End Visibility in Hybrid Networks: Correlating VPC Flow Logs and Thousand Eyes Telemetry for Latency Root Cause Analysis, <i>IEEE ICCMSO2026</i>, 2026. <a href="https://ieeexplore.ieee.org/abstract/document/11644157">IEEE Xplore</a></li>
  <li>Control Plane Convergence in Hybrid Networks with Evaluating Policy Propagation across On-Prem SD-WAN and Cloud Transit Gateways, <i>IEEE ICCMSO2026</i>, 2026. <a href="https://ieeexplore.ieee.org/abstract/document/11644178">IEEE Xplore</a></li>
  <li>From Configuration to Code: A Taxonomy and Migration Framework for Translating Cisco CLI Constructs into Terraform HCL Modules, Best Paper Award, IC3T 2026 (Springer, to appear)</li>
  <li><a href="https://scholar.google.com/citations?user=qokKQxIAAAAJ&hl=en">Google Scholar profile</a></li>
</ul>

<h3>🔄 Lab Rebuild (in progress)</h3>
<p>
  Rebuilding the full lab from scratch on Proxmox with documented, repeatable steps
  (infrastructure as code where possible). Progress log, diagrams and configs are added here
  as each part comes up.
</p>

  <h2>📜 Certifications</h2>
  <ul>
    <li>✅ CCNP Enterprise (Core ENCOR + Wireless Implementation ENWLSI)</li>
    <li>✅ AWS Certified Advanced Networking – Specialty</li>
    <li>✅ Cisco Meraki Solutions Specialist (ECMS)</li>
    <li>✅ CCNA Automation (formerly DevNet Associate)</li>
  </ul>

<h2>📬 Contact</h2>
<ul>
  <li>Email: <a href="mailto:ricky.sriram@gmail.com">ricky.sriram@gmail.com</a></li>
  <li>LinkedIn: <a href="https://www.linkedin.com/in/sriramadityan17/">linkedin.com/in/sriramadityan17</a></li>
  <li>GitHub: <a href="https://github.com/Paladin1797">github.com/Paladin1797</a></li>
</ul>
</body>
