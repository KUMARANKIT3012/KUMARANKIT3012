# Ankit Kumar
 
**Full-stack builder · C++ problem solver · B.E. CSE 2028, Chennai**
 
```text
    ___    _   ____ __ __________   __ ____  ____  ______    ____
   /   |  / | / / //_//  _/_  __/  / //_/ / / /  |/  /   |  / __ \
  / /| | /  |/ / ,<   / /  / /    / ,< / / / / /|_/ / /| | / /_/ /
 / ___ |/ /|  / /| |_/ /  / /    / /| / /_/ / /  / / ___ |/ _, _/
/_/  |_/_/ |_/_/ |_/___/ /_/    /_/ |_\____/_/  /_/_/  |_/_/ |_|
 
```
 
<p>
  <a href="https://www.linkedin.com/in/ankitkumarsist/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/KUMARANKIT3012"><b>GitHub</b></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/ankitkumarsist/"><b>LeetCode</b></a> &nbsp;·&nbsp;
  <a href="https://personal-portfolio-orpin-iota.vercel.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="mailto:ankitkumar16729@gmail.com"><b>Email</b></a>
</p>
 
<p>
  <a href="#who-i-am"><kbd> Who I am </kbd></a>
  <a href="#projects"><kbd> Projects </kbd></a>
  <a href="#timeline"><kbd> Timeline </kbd></a>
  <a href="#how-i-write-code"><kbd> Code </kbd></a>
  <a href="#research-and-credentials"><kbd> Research </kbd></a>
  <a href="#contact"><kbd> Contact </kbd></a>
</p>
 
```text
STATUS  ●  OPEN TO INTERNSHIPS    SDE  /  Backend  /  Full-Stack
```
 
```text
[  OK  ] Loaded education ........ B.E. CSE, Sathyabama, CGPA 9.51
[  OK  ] Mounted /dsa ............ 1,000+ problems, C++, LeetCode 1671
[  OK  ] Started projects.target . 3 full-stack apps, all live
[  OK  ] Started research.service  paper presented, University of Delhi
[  OK  ] Started mentoring ....... 150+ students, 5+ workshops
[  OK  ] Reached target internship  waiting for the right team
```
 
---
 
## Who I am
 
```bash
$ whoami
ankit-kumar
 
$ cat about.txt
B.E. Computer Science and Engineering, 2024-2028
Sathyabama Institute of Science and Technology, Chennai
Technical Team Lead, Institution of Engineers (India) Student Chapter
 
$ echo $CGPA
9.51 / 10    # ranked 11th among 1,700+ B.E. CSE students
```
 
```ts
const ankit = {
  role:      "Software Development Engineer (intern) candidate",
  degree:    "B.E. Computer Science and Engineering, 2028",
  cgpa:      9.51,
  rank:      "11th of 1,700+ in the batch",
  languages: ["C++", "Java", "Python", "JavaScript", "TypeScript", "SQL"],
  frontend:  ["React", "Next.js", "Redux Toolkit", "TanStack Query", "Zustand", "Tailwind CSS"],
  backend:   ["Node.js", "Express.js", "Hono", "REST APIs", "RBAC"],
  data:      ["PostgreSQL", "MongoDB", "Prisma", "Drizzle", "Convex"],
  dsa:       { solved: "1,000+", language: "C++", leetcodeContestRating: 1671 },
  design:    ["OOP", "Low-Level Design", "SOLID principles"],
  lookingFor: "SDE / Backend / Full-Stack internship",
};
```
 
```text
CGPA          █████████▌  9.51 / 10
Class rank    ██████████  11th of 1,700+  (top 1%)
```
 
---
 
## Projects
 
Every project below is deployed. Open the live link first, then read the code.
 
```ts
export const projects: Project[] = [
  {
    name:   "Finance SaaS Platform",
    status: "live",
    pitch:  "link a bank in 3 steps, history back-fills and syncs itself",
    stack:  ["Next.js", "TypeScript", "Hono", "PostgreSQL", "Drizzle", "Clerk", "Plaid"],
    impact: ["multi-tenant data isolation", "3+ analytics modules", "CSV import of 1,000+ records"],
  },
  {
    name:   "Project Management Platform",
    status: "live",
    pitch:  "workspaces, task boards, 4 access levels and an in-app AI assistant",
    stack:  ["React", "Node.js", "Express", "PostgreSQL", "Prisma", "Redux Toolkit", "Clerk", "Groq"],
    impact: ["REST APIs for boards, tasks, comments", "3 task stages", "role-based permissions"],
  },
  {
    name:   "Jotion",
    status: "live",
    pitch:  "real-time document workspace, sessions sync in about a second",
    stack:  ["Next.js", "TypeScript", "Convex", "Clerk", "BlockNote"],
    impact: ["nested document tree", "archive and restore", "light and dark themes"],
  },
];
```
 
| Project | Try it | Read it |
| :-- | :-- | :-- |
| **Finance SaaS Platform** | [Live demo](https://finance-platform-o5o2.vercel.app/sign-in) | [Source code](https://github.com/KUMARANKIT3012/Finance-platform) |
| **Project Management Platform** | [Live demo](https://project-mgt-umber.vercel.app/) | [Source code](https://github.com/KUMARANKIT3012/Project-Management) |
| **Jotion** | [Live demo](https://note-taking-app-nine-fawn.vercel.app/) | [Source code](https://github.com/KUMARANKIT3012/Jotion) |
 
<details>
<summary><b>How each one is put together</b> (architecture sketches)</summary>
 
<br>
 
```text
FINANCE SaaS
  Browser  (Next.js + React, TanStack Query)
     │
     ▼
  Hono API routes ───── Clerk  (auth, per-tenant scoping)
     │
     ├──▶ Drizzle ──▶ PostgreSQL
     └──▶ Plaid ────▶ bank link + transaction sync
  Lemon Squeezy  (subscription billing)
```
 
```text
PROJECT MANAGEMENT
  React + Redux Toolkit  (client)
     │  REST
     ▼
  Express API  (Node.js) ───── Clerk  (auth)
     │                          └─ 4 role-based access levels
     ├──▶ Prisma ──▶ PostgreSQL
     └──▶ Groq API ──▶ in-app assistant
```
 
```text
JOTION
  Next.js + BlockNote editor
     │  live updates
     ▼
  Convex  ◀───── Clerk  (auth)
     └─ nested documents · publish · unpublish · archive · restore
```
 
</details>
 
---
 
## Timeline
 
```bash
$ git log --graph --pretty=format:'%ad  %s' --date=format:'%b %Y'
```
 
```text
* Now       Technical Team Lead, Institution of Engineers (India) Student Chapter
* Dec 2026  McKinsey Forward Program and Agentblazer Champion 2026
* 2026      Chancellor's Scholarship Merit Certificate, rank 11th of 1,700+
* Mar 2026  Presented Strive Hive at ComSIA-2026, University of Delhi
* Feb 2026  IEEE WIE term ends with a Certificate of Recognition
* 2025-26   Luminary Award, second year in a row
* Jul 2025  Joined the IEEE Women in Engineering Executive Committee
* 2024-25   Luminary Award for academic standing and technical contribution
* 2024      Started B.E. Computer Science and Engineering at Sathyabama
```
 
---
 
## How I write code
 
I keep low-level design and SOLID principles in C++ close at hand. Here is the Open/Closed principle in about 40 lines: a new discount rule is a new class, and `Checkout` never changes.
 
<details>
<summary><b>Open the C++ snippet</b> (compiles with g++ -std=c++17, prints 850)</summary>
 
```cpp
#include <iostream>
#include <memory>
#include <utility>
#include <vector>
 
struct Discount {
    virtual ~Discount() = default;
    virtual double apply(double total) const = 0;
};
 
struct Flat : Discount {
    explicit Flat(double off) : off_(off) {}
    double apply(double total) const override { return total - off_; }
private:
    double off_;
};
 
struct Percent : Discount {
    explicit Percent(double pct) : pct_(pct) {}
    double apply(double total) const override { return total * (1.0 - pct_ / 100.0); }
private:
    double pct_;
};
 
class Checkout {
public:
    void add(std::unique_ptr<Discount> rule) { rules_.push_back(std::move(rule)); }
    double total(double amount) const {
        for (const auto& rule : rules_) amount = rule->apply(amount);
        return amount;
    }
private:
    std::vector<std::unique_ptr<Discount>> rules_;
};
 
int main() {
    Checkout cart;
    cart.add(std::make_unique<Percent>(10));
    cart.add(std::make_unique<Flat>(50));
    std::cout << cart.total(1000) << '\n';
}
```
 
</details>
 
---
 
## Research and credentials
 
```text
paper.title    Strive Hive: Application for Data-Driven Health and Fitness Decision Making
paper.venue    ComSIA-2026, University of Delhi (March 2026)
paper.role     co-author, presented
```
 
[Read the paper on SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6440618)
 
```sql
SELECT title, issuer, proof
FROM   credentials;
```
 
| title | issuer | proof |
| :-- | :-- | :-- |
| Machine Learning Specialization | DeepLearning.AI and Stanford Online (Coursera) | [Certificate](https://www.coursera.org/account/accomplishments/specialization/FTU51N5IQOKC) |
| McKinsey Forward Program | McKinsey and Company | [Credly badge](https://www.credly.com/badges/cc85c92a-d4d9-4415-a080-8157f9012b90) |
| Agentblazer Champion 2026 | Salesforce Trailhead | Dec 2026 |
| Chancellor's Scholarship Merit Certificate 2026 | Sathyabama Institute | rank 11th of 1,700+ |
| Luminary Award 2024-25, 2025-26 | Sathyabama Institute | two years running |
 
<details>
<summary><b>Leadership</b></summary>
 
<br>
 
- **Technical Team Lead**, Institution of Engineers (India) Student Chapter, Sathyabama (present)
- **Executive Committee Member**, IEEE Women in Engineering, Sathyabama (Jul 2025 - Feb 2026): ran 5+ technical workshops on web development, competitive programming and algorithms, mentored 150+ students and coordinated speakers and logistics for audiences of 100+.
 
</details>
 
<details>
<summary><b>Full tech stack</b></summary>
 
<br>
 
| | |
| :-- | :-- |
| **Languages** | C++, Java, Python, JavaScript, TypeScript, SQL |
| **Frontend** | React, Next.js, Redux Toolkit, TanStack Query, Zustand, Tailwind CSS |
| **Backend** | Node.js, Express.js, Hono, REST APIs, Authentication, RBAC |
| **Databases and ORMs** | PostgreSQL, MongoDB, Prisma, Drizzle, Convex |
| **Tools** | Git, GitHub, Linux, Postman, Vercel |
| **CS fundamentals** | DSA, OOP, DBMS, Operating Systems, Computer Networks, Low-Level Design, SOLID |
 
</details>
 
---
 
## Contact
 
```text
$ ping ankit
64 bytes from ankit: open to internship conversations
```
 
| | |
| :-- | :-- |
| **Email** | [ankitkumar16729@gmail.com](mailto:ankitkumar16729@gmail.com) |
| **LinkedIn** | [linkedin.com/in/ankitkumarsist](https://www.linkedin.com/in/ankitkumarsist/) |
| **GitHub** | [github.com/KUMARANKIT3012](https://github.com/KUMARANKIT3012) |
| **LeetCode** | [leetcode.com/u/ankitkumarsist](https://leetcode.com/u/ankitkumarsist/) |
| **Portfolio** | [personal-portfolio-orpin-iota.vercel.app](https://personal-portfolio-orpin-iota.vercel.app/) |
 
<sub>Plain Markdown. No images, no external services, nothing to break. Last updated Dec 2026.</sub>
 
