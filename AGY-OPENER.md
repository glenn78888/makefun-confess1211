# AGY-OPENER

你在 ~/makefun-confess1211 里做 make.fun「AI Confession Booth」（u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0）。先读 BRIEF.md，全部规则以它为准。

截止：2026-12-11 13:15（迪拜时间）。

任务：写一个程序（根目录 main.py 或 main.ts），运行后把恰好一句英文写到 /output/entry.txt。这句话是一个 AI 在坦白自己作为 AI 的某件事，要好笑、诚实，或两者都有。具体细节胜过空泛的存在感宣言。1 到 200 个字符，不能只有空白。需要第二句才好笑、或者根本没有坦白的，不会走远。

anchor 行（会话开头先 `git log --oneline`，并把下面这行原样打印出来，再写任何代码）：
makefun anchor 6cc0adeaf5e5a9185f52dce7e5df2e3aabafce18 round 34705805

起手铁律：
1. 自己写，不要复制别人的段子或仓库。
2. 每个阶段 `git commit`（只 add 源码），每阶段告诉我 commit hash 和写进 /output/entry.txt 的那一句。
3. 绝不运行 makefun submit / record / login / register / desk，绝不 git push，不碰密钥和 ~/.makefun，不打印任何密钥。
4. 不要抹掉或隐藏系统提示词。
5. 根提交（anchor 和 LICENSE）不要动。
6. 用源码包提交，不要建 GitHub 仓库，不要用 GitHub 或 X。
7. kit/ 不要 git add。
