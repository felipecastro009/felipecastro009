<img src="assets/header.svg" width="100%" alt="Felipe Castro — Backend Engineer">

<p align="center">
  <a href="https://www.linkedin.com/in/felipe-castro-baa7a7127/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:engfelipecastro@gmail.com"><img src="https://img.shields.io/badge/Email-10374A?style=for-the-badge&amp;logo=gmail&amp;logoColor=62E9CE" alt="Email Felipe"></a>
</p>

## Hi, I’m Felipe 👋

I’m a backend engineer at **[Memed](https://memed.com.br/)** in São Paulo, Brazil. I have **eight years of experience** in backend development, working primarily with **Java, Node.js, Go and PHP**.

## How I think about backend systems

AI can draft a retry loop in seconds. The question I care about is **what happens if the first request succeeded but the response never arrived?**

That one timeout raises three questions I’d bring to a design review.

- **Correctness** — How can the service recognize a repeated request without blocking a legitimate second action?
- **Recovery** — If the process crashes after saving the change but before publishing the event, how will the rest of the system catch up?
- **Verification** — What test would expose a duplicate write, and what signal would tell us it happened in production?

For AI-generated code, my starting point is the failure case. If the implementation and its tests share the same wrong assumption, a green build can hide the bug.
