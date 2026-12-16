```text
  ___   _   _  _   _______ _____   _   ___   ____  ___  ___  ______
 / _ \ | \ | || | / /_   _|_   _| | | / / | | |  \/  | / _ \ | ___ \
/ /_\ \|  \| || |/ /  | |   | |   | |/ /| | | | .  . |/ /_\ \| |_/ /
|  _  || . ` ||    \  | |   | |   |    \| | | | |\/| ||  _  ||    /
| | | || |\  || |\  \_| |_  | |   | |\  \ |_| | |  | || | | || |\ \
\_| |_/\_| \_/\_| \_/\___/  \_/   \_| \_/\___/\_|  |_/\_| |_/\_| \_|
 
 
 
   full-stack builder  |  C++ problem solver  |  CSE '28, Chennai
```
 
<p>
  <a href="#quick-facts"><kbd> Quick facts </kbd></a>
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
 
## Quick facts
 
| | |
| :-- | :-- |
| **Studying** | B.E. Computer Science and Engineering, 2024-2028, Sathyabama Institute of Science and Technology, Chennai |
| **Grades** | CGPA 9.51 / 10, ranked 11th among 1,700+ students (top 1%) |
| **Problem solving** | 1,000+ DSA problems in C++, LeetCode contest rating 1671 |
| **Builds** | Multi-tenant SaaS, role-based task platform, real-time docs workspace |
| **Core stack** | React, Next.js, TypeScript, Node.js, PostgreSQL, Prisma, Drizzle |
| **Leading** | Technical Team Lead, Institution of Engineers (India) Student Chapter |
| **Looking for** | SDE, Backend or Full-Stack internship |
 
```text
CGPA          █████████▌  9.51 / 10
Class rank    ██████████  11th of 1,700+
```
 
---
 
## Projects
 
Every project below is deployed. Open the live link first, then read the code.
 
### Finance SaaS Platform
 
> Link a bank account in 3 steps and your history back-fills and syncs on its own. Each tenant's data stays scoped to its own account.
 
```text
  Browser  (Next.js + React, TanStack Query)
     │
     ▼
  Hono API routes ───── Clerk  (auth, per-tenant scoping)
     │
     ├──▶ Drizzle ──▶ PostgreSQL
     └──▶ Plaid ────▶ bank link + transaction sync
  Lemon Squeezy  (subscription billing)
```
 
- 3+ premium analytics modules and 5+ Recharts KPI cards
- CSV importer handling 1,000+ records per upload
 
**[Live demo](https://finance-platform-o5o2.vercel.app/sign-in)** · **[Source code](https://github.com/KUMARANKIT3012/Finance-platform)**
 
### Project Management Platform
 
> Multi-workspace task boards where assignments, deadlines and permissions are enforced, plus an assistant that answers project questions in context.
 
```text
  React + Redux Toolkit  (client)
     │  REST
     ▼
  Express API  (Node.js) ───── Clerk  (auth)
     │                          └─ 4 role-based access levels
     ├──▶ Prisma ──▶ PostgreSQL
     └──▶ Groq API ──▶ in-app assistant
```
 
- REST APIs for 3 core resources: boards, tasks, comments
- Tasks move through 3 stages with deadlines and assignments
 
**[Live demo](https://project-mgt-umber.vercel.app/)** · **[Source code](https://github.com/KUMARANKIT3012/Project-Management)**
 
### Jotion
 
> A collaborative document workspace with a nested document tree. Two open sessions stay in sync within about a second of each edit.
 
```text
  Next.js + BlockNote editor
     │  live updates
     ▼
  Convex  ◀───── Clerk  (auth)
     └─ nested documents · publish · unpublish · archive · restore
```
 
- Deletes are recoverable through archive and restore
- Light and dark themes
 
**[Live demo](https://note-taking-app-nine-fawn.vercel.app/)** · **[Source code](https://github.com/KUMARANKIT3012/Jotion)**
 
---
 
## Timeline
 
```text
2024      ├─ Started B.E. Computer Science and Engineering at Sathyabama
2024-25   ├─ Luminary Award for academic standing and technical contribution
Jul 2025  ├─ Joined the IEEE Women in Engineering Executive Committee
2025-26   ├─ Luminary Award, second year in a row
Feb 2026  ├─ IEEE WIE term ends with a Certificate of Recognition
Mar 2026  ├─ Presented Strive Hive at ComSIA-2026, University of Delhi
2026      ├─ Chancellor's Scholarship Merit Certificate, rank 11th of 1,700+
Dec 2026  ├─ McKinsey Forward Program and Agentblazer Champion 2026
Now       └─ Technical Team Lead, Institution of Engineers (India) Student Chapter
```
 
---
 
## How I write code
 
I keep low-level design and SOLID principles in C++ close at hand. Here the Open/Closed principle in about 40 lines: a new discount rule is a new class, and `Checkout` never changes.
 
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
 
**Strive Hive: Application for Data-Driven Health and Fitness Decision Making**
Co-authored and presented at ComSIA-2026, University of Delhi, March 2026. [Read the paper on SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6440618)
 
<details>
<summary><b>Certifications and awards</b></summary>
 
<br>
 
| | |
| :-- | :-- |
| **Machine Learning Specialization** | DeepLearning.AI and Stanford Online, Coursera. [Certificate](https://www.coursera.org/account/accomplishments/specialization/FTU51N5IQOKC) |
| **McKinsey Forward Program** | McKinsey and Company, Dec 2026. [Credly badge](https://www.credly.com/badges/cc85c92a-d4d9-4415-a080-8157f9012b90) |
| **Agentblazer Champion 2026** | Salesforce Trailhead, AI and Agentforce, Dec 2026 |
| **Chancellor's Scholarship (2026)** | Ranked 11th among 1,700+ B.E. Computer Science students through semester 4 |
| **Luminary Award** | 2024-25 and 2025-26, Sathyabama Institute |
 
</details>
 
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
| **LeetCode** | [leetcode.com/u/ankitkumarsist](https://leetcode.com/u/ankitkumarsist/) |
| **Portfolio** | [personal-portfolio-orpin-iota.vercel.app](https://personal-portfolio-orpin-iota.vercel.app/) |
 
<sub>Plain Markdown. No images, no external services, nothing to break. Last updated Dec 2026.</sub>
 
