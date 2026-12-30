# Hi, I'm Nydia 🐇

I'm a software engineer in retail, currently building a supplier portal that connects our purchasing team with outside vendors. Before this, I spent about 3 years in the semiconductor test supply chain.

AI agents amplify whatever goes in, good or bad, so requirements, trade-offs and final checks stay on me.

## Notes from work

- **The data wasn't broken.** A document said one dataset was too messy to use. I traced it back to the sync job and found a single missing field, so a redesign became a one-field fix.
- **One person, several companies.** Some vendors have one person handling orders for several companies. One account can now switch between them, while each company's data stays separate.
- **Roll back first, then find out why.** A system that can keep running safely shouldn't be stopped just to investigate. When a release didn't start properly, the previous version went back up first. The cause was found on the test server, and the fix went out the same day.

## Projects

**【[CareerPilot](https://github.com/slen516-afk/Career-Pilot)】** An AI career platform, built by a team of 8 as the final project of a training program. My part was leading the team, building the login and async tasks with Flask, designing the skill-gap questionnaire and its scoring, reviewing the database schema, and running integration and functional tests.

## Writing

- [「做完了」](https://medium.com/@nydia9662_84615/%E5%81%9A%E5%AE%8C%E4%BA%86-6e0dc1f081a5) (in Mandarin)
  What "done" means when work changes hands, and how AI agents can show proof of it.
- [AI 讓開始變便宜了，完成卻沒有](https://medium.com/@nydia9662_84615/ai-%E8%AE%93%E9%96%8B%E5%A7%8B%E8%AE%8A%E4%BE%BF%E5%AE%9C%E4%BA%86-%E5%AE%8C%E6%88%90%E5%8D%BB%E6%B2%92%E6%9C%89-3d176bc985c0) (in Mandarin)
  AI makes starting cheaper, but finishing still takes judgment.

## Tools

| Type | Tools |
|---|---|
| Backend | Python (FastAPI), Node.js (Fastify), *Flask*, *Celery* |
| Frontend | Next.js, *React*, *TypeScript* |
| Database | MySQL, Oracle and MariaDB (read-only), *PostgreSQL*, *Redis* |
| Testing | pytest, Playwright |
| Deployment | Docker, Nginx, GitHub Actions, GCP |

*Italics: used in personal and training projects.*

## Stats

![Most used languages](https://raw.githubusercontent.com/Nunnie0602/Nunnie0602/stats/langs.svg)

![Contribution streak](https://raw.githubusercontent.com/Nunnie0602/Nunnie0602/stats/streak.svg)

[LinkedIn](https://www.linkedin.com/in/nydia-c-b75456222) · [Medium](https://medium.com/@nydia9662_84615) · nydia9662@gmail.com
