# 👋 Welcome to my app

```sql
SELECT * FROM projects WHERE id = 'study_buddy'
```
{: .query bind="projects" #my_project }

**{= my_project.first.name }** — {= my_project.first.story }

I chose this project because I know firsthand how frustrating it is to get stuck on a single technical or coursework problem for hours when a quick 15-minute explanation from someone who already took the class would unlock it.

My aim: Social impact first, with a simple sustainable model for campus or student groups—built for busy college students, especially working, commuter, and returning students who don't have time to wait days for office hours.

My twist: Built for Milwaukee-area college students (like at UWM) with fast, same-evening peer matching by exact course number and topic—such as SQL, networking, or statistics—so students can connect for focused, low-stress 30-minute study sessions online or on campus.