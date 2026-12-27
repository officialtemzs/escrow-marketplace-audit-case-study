# Case Study: Security Audit of an Escrow Marketplace

**Author:** Enoch Lawrence
**Role:** Lead security auditor
**Type:** Static security review across three codebases (code read and scanned; nothing deployed or tested on a live network)

> This is a sanitised case study. The product name, repositories, commit hashes, file
> locations, issue numbers and the exact open findings are left out on purpose. It is
> published with the owner's permission to show the method and the result, not to
> expose any live system.

---

## 1. Context

The product is an escrow-based logistics and e-commerce marketplace. Money is held in
escrow between buyer and seller, so the audit had to cover not just the web app but the
server that moves funds and the smart contracts that hold them. The goal was to find
anything that could lose user funds or data before the platform went live with real money.

## 2. Scope

Three separate codebases:

- A **Rust backend** (axum, sqlx, PostgreSQL).
- A **React / Vite frontend**.
- **Solidity escrow contracts** deployed to two chains.

Also reviewed: the build and deploy scripts, dependency lock files and CI workflows.

Static only. Nothing was deployed or tested on a live or test network; contract
behaviour was checked through the project's own test suites.

## 3. Method

- **Secret scanning** with gitleaks over the full git history of each repository.
- **Dependency analysis**: cargo audit on the backend with each advisory traced to see
  whether the crate is actually compiled in, and npm audit on the frontend.
- **Static analysis**: Semgrep across the backend and frontend, and Slither across the
  escrow contracts.
- **Manual review**: the escrow contracts read line by line, and the sensitive backend
  modules (secrets and configuration, the sign-in flow, the payment path) read directly.
- A broken contract build was fixed and merged first so that analysis could run at all.

## 4. Result

The headline was that **no outsider could drain funds**: there was no bug that let an
unauthorised party take money out of escrow. The findings were about internal power and
defence in depth, not open holes:

- **Contracts (the main theme):** too much power sat in single keys. The priority work
  was moving control to a multisig, restricting where payouts can go, and protecting the
  privileged keys before the contracts held real funds.
- **Backend:** the medium items were shortcuts that existed only on the staging server
  and were gated out of production; the rest were ordinary hardening.
- **Frontend:** defence-in-depth items such as security headers, a content-security
  policy and token-storage hardening.

The work was delivered as a report per team, with each finding rated by severity and
priority, plus developer tickets so the fixes could be tracked and retested.

## 5. What passed

- No secret in any repository or its history.
- No order can pay out more than was deposited for it, and one order's funds cannot be
  spent on another.
- Every function that moves money is protected against reentrancy.
- Strong sign-in: one-time codes stored as keyed hashes, attempt caps, constant-time
  comparison and rate limiting.
- Parameterised queries throughout and no unsafe code on the backend.
- Cross-origin requests are not opened up by default.
- Production refuses the mock providers and test shortcuts used in staging.
- The contract test suites pass on both chains.

## 6. Takeaways

In escrow and smart-contract systems the biggest risk is usually not an outside attacker
but how much power a single key or role holds. Splitting that power across a multisig,
restricting payout destinations, and protecting keys matters more than any one bug.
Layered defaults on the web side, such as security headers and a content-security policy,
are worth closing even when nothing is directly exploitable, because they are the second
line when something else fails.

---

*Sanitised for publication. Prepared by Enoch Lawrence.*
