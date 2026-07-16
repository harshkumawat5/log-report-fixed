Parse the Apache-style access log at `/app/access.log` and write a JSON summary
report to `/app/report.json`.

The report must be a single JSON object with exactly these fields:
- `total_requests`: integer count of non-empty lines in `/app/access.log`
- `unique_ips`: integer count of distinct client IP addresses (first field of each line)
- `top_path`: string path that appears most often in the request line (the token after the HTTP method inside the quoted request)

Success criteria:
1. `/app/report.json` exists.
2. `/app/report.json` is valid JSON and is a JSON object.
3. `total_requests` equals the number of non-empty lines in `/app/access.log`.
4. `unique_ips` equals the number of distinct client IPs in `/app/access.log`.
5. `top_path` is the request path with the highest frequency in `/app/access.log`.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
