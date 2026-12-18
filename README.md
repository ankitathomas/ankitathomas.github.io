# Ankita Therese Thomas

**Software Engineer** | NC, USA  
[LinkedIn](https://linkedin.com/in/ankita-therese-thomas) · [GitHub](https://github.com/ankitathomas)

---

## Profile

Software Engineer with 8+ years of experience building scalable backend services, CI/CD, distributed systems, and developer tools. Deep expertise in Go, Python, and Kubernetes, with a track record of taking complex projects from architecture to production.

---

## Experience

### Software Engineer — Red Hat
*Raleigh, USA · Jun 2020 – Dec 2026*

**Platform & Feature Development**
* Led end-to-end architecture and rollout of Pod Security Admission (PSA) in OpenShift Operator Lifecycle Manager (OLM), authoring the RFC and aligning stakeholders. Engineered backward compatibility by extending a labeling controller, preserving existing permission workflows during the transition.
* Built agentic cluster-update workflow to simplify multi-step cluster update workflows.
* Owned OLM v1 enhancements for the `kubectl-operator` plugin, providing a unified CLI to manage catalogs, discover catalog contents, and install and manage extensions.
* Designed health aggregation for OLM v1 GA, rolling managed-resource statuses into a single signal per operator and adding status and deprecation conditions to surface issues.
* Upstream maintainer of CNCF Operator Framework (2023 – 2026): hosted weekly upstream working group discussions with community participation, and guided contributor code reviews and project roadmap planning.

**Reliability & Operational Improvements**
* Built fail-forward operator upgrades so customers can recover from faulty releases without reinstalling, reducing operational toil for SRE teams managing large fleets of clusters.
* Added support for operators to declare maximum supported platform versions, preventing incompatible updates and resolving high-impact upgrade issues.
* Built a catalog-backed reconciler enabling legacy operators to be managed by OLM v1 without manual migration.

**Build Systems & Developer Productivity**
* Designed channel and deprecation schemas and veneer-based templating for the File Based Catalog (FBC) format, supporting production operator catalogs on FBC.
* Owned bundle and graph deprecation and construction in the `operator-registry` codebase, fixed graph traversal issues that dropped catalog sections, and built a graph validation and visualization debug tool.
* Drove adoption of a downstream Operator Framework monorepo with upstream synchronization across repositories, enabling community contributors to land changes during downstream code freezes.

### OpenShift Intern — Red Hat
*Raleigh, NC · May 2019 – Aug 2019*
* Extended Go/Java config generation with AST parsing, added a release-candidate selection API to the OpenShift Release Controller, and built a Python Prometheus monitor that exports cluster utilization metrics.

### Associate Production Engineer — Yahoo!
*Bangalore, India · Aug 2016 – Jun 2018*
* Designed and built a Go service that discovers and exposes services to users via role-based access with configurable checks, along with a benchmarking tool for VIP and HAProxy load balancers used by SRE across production clusters.

---

## Education

* **Master of Computer Science** — North Carolina State University, Raleigh, NC, USA *(Aug 2018 – May 2020)*
* **Bachelor of Technology in Computer Science and Engineering** — Government Model Engineering College, Cochin, India *(Aug 2012 – Apr 2016)*

---

## Skills

* **Languages:** Golang, Python, Bash, SQL
* **Platforms & Tools:** Kubernetes, OpenShift, Docker, Prow/Jenkins, controller-runtime, Git, Linux, AWS
