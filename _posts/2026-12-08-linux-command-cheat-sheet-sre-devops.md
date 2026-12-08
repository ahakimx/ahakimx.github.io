---
layout: post
title: "Linux Command Cheat Sheet for SRE and DevOps: Task-Based, Tested, and Ready for Incidents"
date: 2026-12-08T09:00:00+0700
description: "A task-based Linux cheat sheet for SREs: logs, text processing, processes, systemd, performance, disk, networking, SSH, tmux and nano, with tested examples."
categories:
  - linux
tags:
  - linux
  - bash
  - cheat-sheet
  - troubleshooting
  - sre
  - command-line
  - english
image:
  path: /assets/img/posts/linux-command-cheat-sheet-sre-devops/cover.png
toc: true
comments: true
lang: en
---
> **Summary**
>
> - Organized by **task**, not alphabetically: find the question you have during an incident, then use the command next to it.
> - Every log one-liner runs against a **practice log you can generate yourself**, so you can check your output against the expected output in this post.
> - Ends with the pitfalls that turn a small incident into a bigger one, and a quick quiz.
{: .prompt-info }

Most Linux cheat sheets list commands from `awk` to `zip`. That is useful for looking up syntax, but during an incident you don't think "which command starts with `s`?". You think "what is listening on port 8080?" or "which endpoint is throwing 5xx?". This cheat sheet is built around those questions.

Conventions used here:

- Commands and output were tested on Linux with GNU coreutils (Ubuntu and Amazon Linux behave the same for everything shown). macOS ships BSD tools, so some flags (`ps --sort`, `du --max-depth`, `stat -c`) differ there.
- `PID`, `nginx`, `app`, and `example.com` are placeholders. Replace them with your own process, service, user, and host.
- Commands that need root are shown with `sudo`.

## Practice log for the examples

The log analysis section uses a small, deterministic access log in the common "combined" format with the request latency as the last field. Generate it once:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">mkdir&#32;-p&#32;~/practice&#32;&amp;&amp;&#32;cd&#32;~/practice</span><span class="ln">cat&#32;&gt;&#32;gen.sh&#32;&lt;&lt;'EOF'</span><span class="ln">ips=(10.0.1.15&#32;10.0.1.22&#32;10.0.2.8&#32;10.0.4.50&#32;10.0.1.15&#32;10.0.3.41&#32;10.0.1.22&#32;10.0.1.15)</span><span class="ln">paths=(/api/orders&#32;/api/login&#32;/health&#32;/api/orders&#32;/api/cart&#32;/api/orders&#32;/api/search&#32;/health)</span><span class="ln">codes=(200&#32;200&#32;200&#32;201&#32;304&#32;404&#32;500&#32;502&#32;503&#32;200&#32;200&#32;200)</span><span class="ln">for&#32;i&#32;in&#32;$(seq&#32;0&#32;299);&#32;do</span><span class="ln">&#32;&#32;ip=${ips[$((i&#32;%&#32;8))]};&#32;p=${paths[$(((i&#32;*&#32;3)&#32;%&#32;8))]};&#32;c=${codes[$(((i&#32;*&#32;7)&#32;%&#32;12))]}</span><span class="ln">&#32;&#32;[&#32;&quot;$p&quot;&#32;=&#32;&quot;/api/orders&quot;&#32;]&#32;&amp;&amp;&#32;[&#32;$((i&#32;/&#32;60))&#32;-eq&#32;3&#32;]&#32;&amp;&amp;&#32;c=503</span><span class="ln">&#32;&#32;[&#32;&quot;$p&quot;&#32;=&#32;&quot;/health&quot;&#32;]&#32;&amp;&amp;&#32;c=200</span><span class="ln">&#32;&#32;m=$((i&#32;/&#32;60));&#32;s=$((i&#32;%&#32;60))</span><span class="ln">&#32;&#32;ms=$((&#32;(i&#32;*&#32;37)&#32;%&#32;400&#32;+&#32;20&#32;));&#32;[&#32;&quot;$c&quot;&#32;-ge&#32;500&#32;]&#32;&amp;&amp;&#32;ms=$((&#32;ms&#32;+&#32;900&#32;))</span><span class="ln">&#32;&#32;printf&#32;'%s&#32;-&#32;-&#32;[08/Dec/2026:10:%02d:%02d&#32;+0000]&#32;&quot;GET&#32;%s&#32;HTTP/1.1&quot;&#32;%s&#32;%s&#32;&quot;-&quot;&#32;&quot;curl/8.5.0&quot;&#32;%sms\n'&#32;&quot;$ip&quot;&#32;&quot;$m&quot;&#32;&quot;$s&quot;&#32;&quot;$p&quot;&#32;&quot;$c&quot;&#32;$((i&#32;*&#32;13&#32;%&#32;5000&#32;+&#32;200))&#32;&quot;$ms&quot;</span><span class="ln">done&#32;&gt;&#32;access.log</span><span class="ln">EOF</span><span class="ln">bash&#32;gen.sh&#32;&amp;&amp;&#32;wc&#32;-l&#32;access.log&#32;&amp;&amp;&#32;head&#32;-2&#32;access.log</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>3 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">300&#32;access.log</span><span class="ln">10.0.1.15&#32;-&#32;-&#32;[08/Dec/2026:10:00:00&#32;+0000]&#32;&quot;GET&#32;/api/orders&#32;HTTP/1.1&quot;&#32;200&#32;200&#32;&quot;-&quot;&#32;&quot;curl/8.5.0&quot;&#32;20ms</span><span class="ln">10.0.1.22&#32;-&#32;-&#32;[08/Dec/2026:10:00:01&#32;+0000]&#32;&quot;GET&#32;/api/orders&#32;HTTP/1.1&quot;&#32;502&#32;213&#32;&quot;-&quot;&#32;&quot;curl/8.5.0&quot;&#32;957ms</span></div></div>
</div></details>

When you split a line on spaces, the fields you will use most are:

| Field | `awk` | Example |
|---|---|---|
| Client IP | `$1` | `10.0.1.15` |
| Timestamp | `$4` | `[08/Dec/2026:10:00:00` |
| Path | `$7` | `/api/orders` |
| Status code | `$9` | `502` |
| Latency | `$NF` (last field) | `957ms` |

Always confirm this mapping on a real log before trusting it: <code>awk '{print $1, $4, $7, $9, $NF}' access.log &#124; head -3</code>.

## 1. Find your way around

| I want to… | Command |
|---|---|
| See where I am | `pwd` |
| List files with sizes, newest last | `ls -lahtr` |
| Go back to the previous directory | `cd -` |
| Find logs changed in the last 30 minutes | `find /var/log -name "*.log" -mmin -30` |
| Find files larger than 100 MB | `sudo find / -xdev -type f -size +100M 2>/dev/null` |
| Find old temp files (review before deleting) | `find /tmp -name "*.tmp" -mtime +7 -print` |
| See permissions, owner, and timestamps of a file | `stat file` |
| Check what a file really is | `file mystery.bin` |
| Copy and keep permissions and timestamps | `cp -a src/ dst/` |
| Create nested directories | `mkdir -p a/b/c` |
| Resolve the real path behind a symlink | `realpath current` |

`find … -print` first, `find … -delete` only after you have read the list. `-xdev` keeps `find` on one filesystem, so it does not wander into `/proc` or network mounts.

## 2. Read files and follow logs

| I want to… | Command |
|---|---|
| Page through a big file (search with `/`, next match `n`) | `less /var/log/syslog` |
| Page without wrapping long lines | `less -S access.log` |
| First or last lines | `head -n 20 file`, `tail -n 100 file` |
| Follow a log, even across rotation | `tail -F /var/log/nginx/access.log` |
| Skip a header line | `tail -n +2 data.csv` |
| Count lines | `wc -l access.log` |
| Show hidden characters (tabs, `\r`) | `cat -A script.sh` |
| Read rotated, compressed logs together | <code>zcat -f access.log access.log.1.gz &#124; wc -l</code> |

`tail -f` follows the open file descriptor. After log rotation it keeps watching the old, renamed file and you see nothing new. `tail -F` follows the **name** and reopens the new file.

## 3. Search and slice text

| I want to… | Command |
|---|---|
| Search recursively with line numbers, case-insensitive | `grep -rni "timeout" /etc/nginx/` |
| Lines that do **not** match | `grep -v "/health" access.log` |
| Count matching lines | `grep -c " 404 " access.log` |
| Print only the matching part | `grep -o "/api/[a-z]*" access.log` |
| Match one of several patterns | <code>grep -E "error&#124;fatal&#124;panic" app.log</code> |
| Context around a match | `grep -B3 -A3 "OOM" /var/log/syslog` |
| Whole words only | `grep -w "fail" app.log` |
| Cut fields by a delimiter | `cut -d: -f1 /etc/passwd` |
| Filter rows by a condition | `awk -F: '$3 >= 1000 {print $1}' /etc/passwd` |
| Print a line range | `sed -n '10,20p' file` |
| Replace in place, keeping a backup | `sed -i.bak 's/old/new/g' file` |
| Strip everything up to a key | `sed 's/.*msg=//' app.log` |
| Print only one key's value | `sed -n 's/.*msg="\([^"]*\)".*/\1/p' app.log` |
| Squeeze repeated spaces | `tr -s ' ' < file` |
| Run a command per input line | <code>cat hosts.txt &#124; xargs -r -n1 ping -c1</code> |
| Pull fields from JSON | `jq -r '.items[].metadata.name' pods.json` |
| Align columns | `column -t file` |

Try two of them on the practice log:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">grep&#32;-c&#32;&quot;&#32;404&#32;&quot;&#32;access.log</span><span class="ln">grep&#32;-o&#32;&quot;/api/[a-z]*&quot;&#32;access.log&#32;&#124;&#32;sort&#32;&#124;&#32;uniq&#32;-c&#32;&#124;&#32;sort&#32;-rn</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">22</span><span class="ln">&#32;&#32;&#32;&#32;113&#32;/api/orders</span><span class="ln">&#32;&#32;&#32;&#32;&#32;38&#32;/api/search</span><span class="ln">&#32;&#32;&#32;&#32;&#32;38&#32;/api/login</span><span class="ln">&#32;&#32;&#32;&#32;&#32;37&#32;/api/cart</span></div></div>
</div></details>

## 4. SRE one-liners for access logs

Almost every log question is the same pipeline: **extract a field → `sort` → `uniq -c` → `sort -rn` → `head`**. `uniq` only merges *adjacent* lines, which is why the first `sort` is not optional.

| Question | One-liner |
|---|---|
| Top 5 client IPs | <code>awk '{print $1}' access.log &#124; sort &#124; uniq -c &#124; sort -rn &#124; head -5</code> |
| Requests per status code | <code>awk '{print $9}' access.log &#124; sort &#124; uniq -c &#124; sort -rn</code> |
| 5xx per minute | <code>awk '$9 &gt;= 500 {print substr($4, 14, 5)}' access.log &#124; sort &#124; uniq -c</code> |
| Endpoints with the most 5xx | <code>awk '$9 &gt;= 500 {print $7}' access.log &#124; sort &#124; uniq -c &#124; sort -rn</code> |
| Overall error rate | `awk '{t++} $9 >= 500 {e++} END {printf "total=%d 5xx=%d rate=%.2f\n&quot;,&#32;t,&#32;e,&#32;e/t*100}'&#32;access.log</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&#32;&#32;&#32;&#32;&#32;22&#32;/api/orders</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;3&#32;/api/search</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;3&#32;/api/cart</span><span class="ln">total=300&#32;5xx=68&#32;rate=22.67%</span></div></div>
</div></details>

That is the shape of a good finding: **when** (10:03), **where** (`/api/orders`), and **how bad** (22.67% of all requests failed). Comparing timestamps as strings works here because every line uses the same fixed-width format inside the same day.

p95 latency with the nearest-rank method: sort the values, then take the value at position `ceil(0.95 × N)`.

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">awk&#32;'{sub(/ms$/,&#32;&quot;&quot;,&#32;$NF);&#32;print&#32;$NF}'&#32;access.log&#32;&#124;&#32;sort&#32;-n&#32;\</span><span class="ln">&#32;&#32;&#124;&#32;awk&#32;'{a[NR]&#32;=&#32;$1}&#32;END&#32;{i&#32;=&#32;int(NR&#32;*&#32;0.95);&#32;if&#32;(i&#32;&lt;&#32;NR&#32;*&#32;0.95)&#32;i++;&#32;print&#32;&quot;p95&#32;=&quot;,&#32;a[i]&#32;&quot;ms&quot;}'</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">p95&#32;=&#32;1226ms</span></div></div>
</div></details>

### Extract fields from key=value logs

Application logs often look like `level=ERROR svc=orders msg="redis timeout after 1500ms"`. Counting messages means cutting away everything except the value you care about, and `sed` does that well. Create a small sample:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">cat&#32;&gt;&#32;app.log&#32;&lt;&lt;'EOF'</span><span class="ln"><span class="bad">2026-12-08T10:03:01Z&#32;level=ERROR&#32;svc=orders&#32;req_id=a1&#32;msg=&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span></span><span class="ln">2026-12-08T10:03:02Z&#32;level=INFO&#32;svc=orders&#32;req_id=a2&#32;msg=&quot;order&#32;created&quot;</span><span class="ln"><span class="bad">2026-12-08T10:03:04Z&#32;level=ERROR&#32;svc=orders&#32;req_id=a3&#32;msg=&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span></span><span class="ln">2026-12-08T10:03:05Z&#32;level=WARN&#32;svc=cart&#32;req_id=a4&#32;msg=&quot;slow&#32;query&#32;took&#32;1.2s&quot;</span><span class="ln"><span class="bad">2026-12-08T10:03:07Z&#32;level=ERROR&#32;svc=orders&#32;req_id=a5&#32;msg=&quot;upstream&#32;connect&#32;error&quot;&#32;retry=2</span></span><span class="ln"><span class="bad">2026-12-08T10:03:09Z&#32;level=ERROR&#32;svc=orders&#32;req_id=a6&#32;msg=&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span></span><span class="ln">2026-12-08T10:03:11Z&#32;level=INFO&#32;svc=cart&#32;req_id=a7&#32;msg=&quot;cart&#32;updated&quot;</span><span class="ln">EOF</span></div></div>

**Step 1: strip everything up to the key.** `.*msg=` matches from the start of the line through `msg=`, and replacing it with nothing leaves only what comes after:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln"><span class="bad">grep&#32;&quot;level=ERROR&quot;&#32;app.log&#32;&#124;&#32;sed&#32;'s/.*msg=//'</span></span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span><span class="ln">&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span><span class="ln"><span class="bad">&quot;upstream&#32;connect&#32;error&quot;&#32;retry=2</span></span><span class="ln">&quot;redis&#32;timeout&#32;after&#32;1500ms&quot;</span></div></div>
</div></details>

Quick and often enough, but the quotes are still there, and on the third line the field after `msg` (`retry=2`) came along too.

**Step 2: remove the quotes too.** Two substitutions separated by `;`: the first strips through `msg="`, the second removes a quote at the end of the line (`$`):

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln"><span class="bad">grep&#32;&quot;level=ERROR&quot;&#32;app.log&#32;&#124;&#32;sed&#32;'s/.*msg=&quot;//;&#32;s/&quot;$//'</span></span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln"><span class="bad">upstream&#32;connect&#32;error&quot;&#32;retry=2</span></span><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span></div></div>
</div></details>

Clean, except for the line where `msg` is not the last field: there the closing quote is not at the end of the line, so the second substitution does not match.

**Step 3: capture only the value (works wherever the key is).** Match the whole line, capture what sits between the quotes with `\(...\)`, and replace the line with the capture `\1`. `-n` turns off automatic printing and `p` prints only lines where the substitution happened, so lines without `msg=` disappear instead of passing through unchanged:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln"><span class="bad">grep&#32;&quot;level=ERROR&quot;&#32;app.log&#32;&#124;&#32;sed&#32;-n&#32;'s/.*msg=&quot;\([^&quot;]*\)&quot;.*/\1/p'</span></span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln"><span class="bad">upstream&#32;connect&#32;error</span></span><span class="ln">redis&#32;timeout&#32;after&#32;1500ms</span></div></div>
</div></details>

`[^"]*` means "any characters except a quote", so the capture stops at the closing quote no matter what follows it. Now the usual count works:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln"><span class="bad">grep&#32;&quot;level=ERROR&quot;&#32;app.log&#32;&#124;&#32;sed&#32;-n&#32;'s/.*msg=&quot;\([^&quot;]*\)&quot;.*/\1/p'&#32;&#124;&#32;sort&#32;&#124;&#32;uniq&#32;-c&#32;&#124;&#32;sort&#32;-rn</span></span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;3&#32;redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln"><span class="bad">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;upstream&#32;connect&#32;error</span></span></div></div>
</div></details>

The same pattern works for any key. Values without spaces don't need quotes, so match "anything except a space" instead:

| I want… | Command |
|---|---|
| Count per level | `sed -n 's/.*level=\([A-Z]*\).*/\1/p' app.log` then `sort`, `uniq -c` |
| Requests of one ID | `grep "req_id=a5" app.log` |
| A value without quotes | `sed -n 's/.* svc=\([^ ]*\).*/\1/p' app.log` |
| Two fields at once (extended regex) | `sed -E -n 's/.*svc=([^ ]+).*msg="([^"]*)".*/\1: \2/p' app.log` |
| The `grep` alternative | `grep -o 'msg="[^"]*"' app.log` then `cut -d'"' -f2` |

Two fields at once tells you which service produces which error:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">sed&#32;-E&#32;-n&#32;'s/.*svc=([^&#32;]+).*msg=&quot;([^&quot;]*)&quot;.*/\1:&#32;\2/p'&#32;app.log&#32;&#124;&#32;sort&#32;&#124;&#32;uniq&#32;-c&#32;&#124;&#32;sort&#32;-rn</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;3&#32;orders:&#32;redis&#32;timeout&#32;after&#32;1500ms</span><span class="ln"><span class="bad">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;orders:&#32;upstream&#32;connect&#32;error</span></span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;orders:&#32;order&#32;created</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;cart:&#32;slow&#32;query&#32;took&#32;1.2s</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;cart:&#32;cart&#32;updated</span></div></div>
</div></details>

With `-E` (extended regex), groups are plain `( )` instead of `\( \)` and `+` works without a backslash. `.*` is greedy: if a key appears twice in a line, `s/.*msg=//` strips through the **last** occurrence. When the log is JSON instead of key=value, use `jq -r '.msg'` rather than `sed`.

## 5. Permissions and ownership

| I want to… | Command |
|---|---|
| Permissions as a number, with owner | `stat -c '%a %U:%G %n' file` |
| Owner read/write, group read, others nothing | `chmod 640 file` |
| Make a script executable | `chmod u+x deploy.sh` |
| Let a group read a directory tree | `chmod -R g+rX /srv/app` |
| Change owner recursively | `sudo chown -R app:app /srv/app` |
| Which groups a user is in | `id app` |
| Run a command as another user | `sudo -u app whoami` |
| Find the directory that blocks access | `namei -l /srv/app/config/app.yaml` |
| Default permissions for new files | `umask` |

`namei -l` prints every directory on the path with its permissions. A user needs execute (`x`) on **every** directory to reach a file, so the line without `x` for that user is your answer:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>server</span><em>bash</em></div><div class="lab-term__body"><span class="ln">namei&#32;-l&#32;/tmp/p/a/b/f</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>7 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">f:&#32;/tmp/p/a/b/f</span><span class="ln">drwxr-xr-x&#32;root&#32;root&#32;/</span><span class="ln">drwxrwxrwt&#32;root&#32;root&#32;tmp</span><span class="ln">drwxr-xr-x&#32;root&#32;root&#32;p</span><span class="ln">drwx------&#32;root&#32;root&#32;a</span><span class="ln">drwxr-xr-x&#32;root&#32;root&#32;b</span><span class="ln">-rw-r--r--&#32;root&#32;root&#32;f</span></div></div>
</div></details>

Here `a` is `drwx------`: only root can enter it, so nobody else can read `f`, even though `f` itself is world-readable.

## 6. Processes

| I want to… | Command |
|---|---|
| Top memory consumers | <code>ps aux --sort=-%mem &#124; head</code> |
| Top CPU consumers | <code>ps aux --sort=-%cpu &#124; head</code> |
| Find a process by name, with its command line | `pgrep -a nginx` |
| Details of one process | `ps -o pid,ppid,user,stat,etime,cmd -p PID` |
| Live view | `top` (press `1` for per-CPU, `M` to sort by memory) |
| Ask a process to stop, then force it | `kill PID`, wait, then `kill -9 PID` |
| Open files and sockets of a process | `sudo lsof -p PID` |
| Count open file descriptors | <code>sudo ls /proc/PID/fd &#124; wc -l</code> |
| See its limits (max open files) | `cat /proc/PID/limits` |
| Watch its system calls | `sudo strace -f -p PID` |
| Lower its priority | `renice -n 10 -p PID` |

`kill PID` sends SIGTERM, which lets the program close connections and flush data. `kill -9` (SIGKILL) cannot be caught: no cleanup, possibly corrupted files. Use it only when SIGTERM did not work.

## 7. Services and system logs (systemd)

| I want to… | Command |
|---|---|
| Is it running, and why not? | `systemctl status nginx` |
| Restart or reload config | `sudo systemctl restart nginx`, `sudo systemctl reload nginx` |
| Start now and at boot | `sudo systemctl enable --now nginx` |
| Show the unit file actually used | `systemctl cat nginx` |
| Apply edited unit files | `sudo systemctl daemon-reload` |
| List failed units | `systemctl --failed` |
| Logs of one service, last 10 minutes, errors only | `journalctl -u nginx --since "10 min ago" -p err --no-pager` |
| Follow a service's logs | `journalctl -u nginx -f` |
| Logs since the last boot | `journalctl -b` |
| Kernel messages (OOM killer, disk errors) | <code>sudo dmesg -T &#124; tail -50</code> |

`systemctl status` shows the last few log lines and the exit code, so it is usually the fastest first look. Validate configuration before restarting: `sudo nginx -t`, `sudo sshd -t`, or the equivalent for your service. A failed restart turns a degraded service into a down one.

## 8. Performance: the first 60 seconds

This follows the order from Netflix's "Linux Performance Analysis in 60,000 Milliseconds". Each command answers one question.

| Question | Command | What to look for |
|---|---|---|
| How loaded, and is it rising? | `uptime` | load averages (1, 5, 15 min) compared with the CPU count (`nproc`) |
| Any kernel errors? | <code>sudo dmesg -T &#124; tail</code> | OOM killer, I/O errors, dropped packets |
| CPU, memory, swap at a glance | `vmstat 1` | `r` above CPU count = CPU saturated; `si`/`so` > 0 = swapping; high `wa` = waiting on disk |
| Is one CPU pegged? | `mpstat -P ALL 1` | a single core at 100% (single-threaded bottleneck) |
| Which process uses CPU? | `pidstat 1` | the PID behind the load |
| Is the disk the bottleneck? | `iostat -xz 1` | `%util` near 100, high `await`, `aqu-sz` above 1 |
| Is memory really low? | `free -m` | the `available` column, not `free` |
| Network throughput and errors | `sar -n DEV 1`, `sar -n TCP,ETCP 1` | interface near its limit, retransmits |
| Is anything stalling on CPU, memory, or I/O? | `cat /proc/pressure/{cpu,memory,io}` | `some avg10` above a few percent |

`mpstat`, `pidstat`, `iostat`, and `sar` come from the `sysstat` package (`sudo apt install sysstat` or `sudo dnf install sysstat`).

## 9. Disk and filesystems

| I want to… | Command |
|---|---|
| Free space per filesystem | `df -h` |
| Free inodes (millions of tiny files) | `df -i` |
| Biggest directories on this filesystem | <code>sudo du -xh --max-depth=1 / 2&gt;/dev/null &#124; sort -h &#124; tail</code> |
| Block devices and mount points | `lsblk` |
| What is mounted where, with options | `findmnt` |
| Deleted files still holding space | `sudo lsof +L1` |
| Empty a log file that a process holds open | `sudo truncate -s 0 /var/log/app/app.log` |

**When `df` says full but `du` cannot find the space:** a process still has a deleted file open (often a log removed with `rm` instead of rotated). `lsof +L1` lists open files with no remaining directory entry. Restart that process, or truncate the file through `/proc/PID/fd/N`, to release the space.

## 10. Networking

| I want to… | Command |
|---|---|
| IP addresses, brief | `ip -br a` |
| Routing table, and the route to one host | `ip r`, `ip r get 10.0.2.8` |
| What is listening, and which process | `sudo ss -tulpn` |
| Socket summary (TIME_WAIT, established) | `ss -s` |
| Count established TCP connections | <code>ss -tan state established &#124; wc -l</code> |
| Status code and timing of a URL | `curl -sS -o /dev/null -w "%{http_code} %{time_total}s\n" https://example.com` |
| Verbose TLS and headers | `curl -v https://example.com` |
| Test one backend IP for a hostname | `curl -v --resolve example.com:443:10.0.2.8 https://example.com/` |
| DNS answer from DNS servers | `dig +short example.com` |
| What the system resolver returns (includes `/etc/hosts`) | `getent hosts example.com` |
| Is a TCP port reachable? | `nc -zv db.internal 5432` |
| Path and packet loss per hop | `mtr -rwc 10 example.com` |
| Capture 20 packets on port 443 | `sudo tcpdump -i any -nn -c 20 port 443` |
| Firewall rules with counters | `sudo iptables -L -n -v --line-numbers` or `sudo nft list ruleset` |

Two things that save time:

- **`ss -tulpn` without `sudo`** lists ports but not process names for other users' processes.
- **`dig` asks DNS servers directly; applications use the system resolver.** If `dig` and `getent hosts` disagree, check `/etc/hosts` and `/etc/nsswitch.conf`: the application is probably getting a different answer than you are.

## 11. Archives and file transfer

| I want to… | Command |
|---|---|
| Create a compressed archive | `tar czf backup.tgz /etc/nginx` |
| List contents without extracting | `tar tzf backup.tgz` |
| Extract into a specific directory | `tar xzf backup.tgz -C /tmp/restore` |
| Preview a sync, then run it | `rsync -avz --dry-run src/ host:/dst/`, then drop `--dry-run` |
| Copy one file over SSH | `scp file.tgz user@host:/tmp/` |
| Verify a file after transfer | `sha256sum file.tgz` |

With `rsync`, a trailing slash matters: `src/` copies the *contents* of `src`, while `src` copies the directory itself into the destination.

## 12. SSH

| I want to… | Command |
|---|---|
| Connect with a specific key | `ssh -i ~/.ssh/key.pem user@host` |
| Create a modern key pair | `ssh-keygen -t ed25519 -C "you@laptop"` |
| Install your public key on a server | `ssh-copy-id user@host` |
| Go through a bastion host | `ssh -J user@bastion user@private-host` |
| Reach a remote port locally | `ssh -L 8080:localhost:80 user@host` then open `localhost:8080` |
| Debug a failing connection | `ssh -v user@host` |
| Fix "unprotected private key file" | `chmod 600 ~/.ssh/key.pem` |

Save repeated options in `~/.ssh/config`:

```text
Host web-prod
  HostName 10.0.1.15
  User ubuntu
  IdentityFile ~/.ssh/web-prod.pem
  ProxyJump bastion
```

After that, `ssh web-prod` is enough.

## 13. tmux and nano

Remote troubleshooting sessions (and many live technical interviews) happen in exactly these two tools.

**tmux** (the prefix is `Ctrl+b`, press it, release, then the key):

| I want to… | Keys / command |
|---|---|
| Start a named session | `tmux new -s debug` |
| Detach, keep it running | `Ctrl+b` then `d` |
| List and reattach | `tmux ls`, `tmux attach -t debug` |
| Split left/right | `Ctrl+b` then `%` |
| Split top/bottom | `Ctrl+b` then `"` |
| Move between panes | `Ctrl+b` then arrow key |
| Zoom a pane (toggle) | `Ctrl+b` then `z` |
| Scroll back (copy mode), exit with `q` | `Ctrl+b` then `[` |
| New window, next window | `Ctrl+b` then `c`, `Ctrl+b` then `n` |

A layout that works well: logs (`tail -F`) in one pane, your commands in the other.

**nano** (`^` means `Ctrl`, `M-` means `Alt`):

| I want to… | Keys |
|---|---|
| Open with line numbers | `nano -l file` |
| Search, then next match | `^W`, then `M-W` |
| Go to a line number | `^_` (or `M-G`) |
| Cut a line, paste it | `^K`, `^U` |
| Undo, redo | `M-U`, `M-E` |
| Save, exit | `^O` then `Enter`, `^X` |

Back up before editing anything important: `sudo cp -a app.conf app.conf.bak.$(date +%F)`.

## 14. Shell productivity

| I want to… | Command / keys |
|---|---|
| Search command history | `Ctrl+R`, type, `Ctrl+R` again for older matches |
| Rerun the last command with sudo | `sudo !!` |
| Reuse the last argument | `!$` or `Alt+.` |
| Exit code of the last command (0 = success) | `echo $?` |
| Send output and errors to a file | `cmd > out.log 2>&1` |
| See output and save it | <code>cmd &#124; tee out.log</code> |
| Repeat a command every 2 seconds | `watch -n 2 'ss -s'` |
| Give up after 5 seconds | `timeout 5 curl -s http://localhost:8080/health` |
| Stop a script on the first error | `set -euo pipefail` at the top |
| Fail loudly when a variable is empty | `rm -rf "${DIR:?is empty}"/` |

## 15. Pitfalls

| Pitfall | What happens | Do this instead |
|---|---|---|
| `rm -rf "$DIR"/` with an empty `$DIR` | expands to `rm -rf /` | `"${DIR:?}"`, `set -u`, and `ls` the target first |
| `uniq -c` without `sort` | duplicates are counted separately | always <code>sort &#124; uniq -c</code> |
| `kill -9` as the first move | no cleanup, half-written files | `kill`, wait a few seconds, then `-9` |
| `df` full, `du` shows little | a deleted file is still open | `lsof +L1`, restart or truncate |
| `chmod 777` to "fix" access | anyone can modify the file | `namei -l` to find the missing bit |
| `sed -i` without a backup | no way back after a bad regex | `sed -i.bak`, then `diff file.bak file` |
| Script fails with `$'\r': command not found` | Windows line endings | `cat -A` shows `^M`, fix with `sed -i 's/\r$//' script.sh` |
| `tail -f` after log rotation | output stops | `tail -F` |
| Trusting `dig` over the app | app reads `/etc/hosts` too | `getent hosts name` |
| Restarting with a broken config | service goes from degraded to down | validate first (`nginx -t`, `sshd -t`) |

The `uniq` trap is worth seeing once:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>~/practice</span><em>bash</em></div><div class="lab-term__body"><span class="ln">printf&#32;&quot;b\na\nb\na\n&quot;&#32;&#124;&#32;uniq&#32;-c</span><span class="ln">printf&#32;&quot;b\na\nb\na\n&quot;&#32;&#124;&#32;sort&#32;&#124;&#32;uniq&#32;-c</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>6 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;b</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;a</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;b</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;1&#32;a</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;2&#32;a</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;2&#32;b</span></div></div>
</div></details>

<section class="lab-quiz" aria-label="Quiz">
<div class="lab-quiz__head"><strong>Check yourself</strong><span>3 questions</span><span class="lab-quiz__score">0/3</span></div>
<div class="lab-q"><p>1. A service writes to <code>/var/log/app.log</code>. Someone deleted the file with <code>rm</code>, but <code>df -h</code> still shows the disk 98% full. What is the fastest way to confirm why?</p><button type="button"><code>du -sh /var/log</code></button><button type="button" data-right="1"><code>sudo lsof +L1</code></button><button type="button"><code>df -i</code></button><div class="lab-q__why">The process still holds the deleted file open, so the blocks are not freed. <code>lsof +L1</code> lists open files that no longer have a directory entry; <code>du</code> cannot see them at all.</div></div>
<div class="lab-q"><p>2. You need the number of 5xx responses per minute from an access log. Which part of the pipeline is required for <code>uniq -c</code> to count correctly?</p><button type="button"><code>head</code></button><button type="button" data-right="1"><code>sort</code> before <code>uniq -c</code></button><button type="button"><code>sort -rn</code> after <code>uniq -c</code></button><div class="lab-q__why"><code>uniq</code> only merges adjacent identical lines. Sorting first puts identical minutes next to each other.</div></div>
<div class="lab-q"><p>3. <code>dig +short api.internal</code> returns <code>10.0.2.8</code>, but the application keeps connecting to <code>10.255.255.1</code>. What should you check?</p><button type="button" data-right="1"><code>getent hosts api.internal</code> and <code>/etc/hosts</code></button><button type="button">the TTL in the <code>dig</code> output</button><button type="button"><code>ss -tulpn</code> on the client</button><div class="lab-q__why">Applications use the system resolver, which reads <code>/etc/hosts</code> according to <code>/etc/nsswitch.conf</code>. <code>dig</code> bypasses both and asks DNS servers directly.</div></div>
</section>

## Wrapping up

You don't need to memorize every row. Learn the pattern for each task: **extract, sort, count** for logs; **status, logs, validate, restart** for services; **USE (utilization, saturation, errors) in a fixed order** for performance; and **one hop at a time** for networking. Keep this page open in a second tmux pane, and generate the practice log whenever you want to rehearse.

## References

- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html)
- [man7.org Linux man pages (ss, ip, lsof, namei, proc)](https://man7.org/linux/man-pages/index.html)
- [systemd: journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [systemd: systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [Netflix Tech Blog: Linux Performance Analysis in 60,000 Milliseconds](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55)
- [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html)
- [Linux kernel docs: PSI, Pressure Stall Information](https://docs.kernel.org/accounting/psi.html)
- [tmux wiki: Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)
- [GNU nano: cheat sheet](https://www.nano-editor.org/dist/latest/cheatsheet.html)
- [OpenSSH manual pages](https://www.openssh.com/manual.html)
