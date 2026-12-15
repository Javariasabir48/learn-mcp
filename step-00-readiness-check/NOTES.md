# Step 00: Readiness check

Recorded on 15 December 2026. Statuses below use only what I confirmed. Anything not confirmed is **Pending**.

## Tool versions

I ran these commands earlier and reported the versions below.

| Tool | Version | Result |
| --- | --- | --- |
| Node.js | 24.18.0 | Printed a version. It is below the required 24.22.1. |
| npm | 11.16.0 | Printed a version. |
| Git | 2.56.0 | Printed a version. |
| Wrangler | 4.173.1 | Printed a version. |

## Seven checks

| Check | Passed? | What I learned |
| --- | --- | --- |
| 1. Git and GitHub | Pending | I forked the repository and cloned it in GitHub Desktop. I committed `NOTES.md` with the message `step-00: readiness check` and clicked **Push origin**. Creating the tag `step-00-done` is still Pending, so this check is not finished. |
| 2. The terminal | Pending | I ran terminal commands and confirmed Node.js 24.18.0, npm 11.16.0, Git 2.56.0, and Wrangler 4.173.1. Node.js is below 24.22.1, so that requirement is not met. Setting an environment variable and reading it in a new terminal window is still Pending. |
| 3. Reading TypeScript | Passed | I answered the `checkStock` questions. `safeParse` fails for an invalid quantity, such as `2.5`, before any request is sent. `await` waits for an asynchronous operation. If the stock service answers 404, the message includes that status. |
| 4. HTTP, JSON and APIs | Pending | The `curl.exe` request has not been confirmed. |
| 5. SQL basics | Passed | Karachi Foods has total sales of 500. Lahore Traders is excluded because its order total is 50, which does not satisfy `WHERE o.total > 100`. |
| 6. Keeping secrets safe | Pending | The full check has not been verified. |
| 7. Working with Claude in a Claude project | Pending | I used Cursor with my local `learn-mcp` folder. I could not confirm the required Claude project steps, so this check stays Pending. |

## Reflection

These three lines are a draft. I will edit them into my own words before I commit this update. They do not mark pending work as finished.

- **What I learned:** My fork is my own copy of the bootcamp. I can commit `NOTES.md` and push it from GitHub Desktop. `checkStock` rejects a bad quantity before it calls the stock service, and the SQL query keeps only Karachi Foods, with sales of 500.
- **What was difficult and how I got past it:** Node.js 24.18.0 is below 24.22.1, and the Claude project steps do not match Cursor one-for-one. I recorded the versions I actually saw and left the tag, the environment-variable test, the HTTP check, secrets, and the Claude project as Pending.
- **What I want to learn next on my own:** I will raise Node.js to 24.22.1 or later, then finish the pending checks and add the `step-00-done` tag only after I have done that work myself.
