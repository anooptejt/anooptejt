# Hi, I’m Anoop Tej Thotapalli

**Distinguished Engineer · AI DevOps Strategist · Bengaluru, India**

A deployment webhook returns HTTP 500. The pipeline has already started.

**Would you click Retry?**

I once [proposed a fix in Spinnaker](https://github.com/spinnaker/spinnaker/pull/7747) for that situation. I focused on the service reading an empty response. The reviewers asked a better question. Why was the other service sending an empty response in the first place?

My pull request was closed. [The fix that shipped, by @jasonmcintosh](https://github.com/spinnaker/spinnaker/pull/7818), changed how the services handled the response and added a test. Read the two changes side by side. Which test would you have written first?

## What I work on

Over 17 years in engineering, I’ve gone from troubleshooting production systems to designing cloud platforms and building AI-assisted delivery workflows. I work with teams on three questions.

- What can an AI agent verify before recommending a change?
- Who has enough context and authority to approve it?
- How will we know the change actually helped?

## Read the code, join a discussion or try an interview question

- **Code** · [Halyard restart webhook](https://github.com/OpsMx/enterprise-spinnaker/pull/115) and [Kubernetes service configuration](https://github.com/OpsMx/enterprise-spinnaker/pull/116), two changes I contributed to OpsMx.
- **Talk** · [Argo CD for continuous delivery](https://www.opsmx.com/webinars/argocd-for-continuous-delivery-a-migration-blueprint/). How would you plan a migration while teams are still shipping?
- **Field note** · [The AI Could Write Terraform. It Missed the Feature Flag.](https://anoopt0106.medium.com/the-ai-could-write-terraform-it-missed-the-feature-flag-3f2f3c787d5c)
- **Interview practice** · [AI wrote the Kubernetes YAML. Would you deploy it?](https://anooptejt.github.io/askanooptejthotapalli/interview/the-devops-interview-when-ai-can-already-write-the-yaml/)

I also make [stories and activities for families](https://anooptejt.github.io/wonderabouts/). A child asking “What happens if I press it twice?” is already halfway to a distributed systems interview.

**Have an engineering problem worth teaching?** [Let’s compare notes](https://www.linkedin.com/in/anooptej-t-a3754b77/). I enjoy collaborating with engineers, educators and open-source maintainers on practical ways to teach engineering judgment.
