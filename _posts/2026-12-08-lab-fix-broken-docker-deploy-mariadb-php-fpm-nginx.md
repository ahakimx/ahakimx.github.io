---
layout: post
title: "Fix a Broken Docker Deployment Script for MariaDB, PHP-FPM and Nginx"
date: 2026-12-08T09:00:00+0700
description: "Troubleshoot a broken Bash deployment script for a MariaDB, PHP-FPM and nginx stack in Docker, one error at a time, from container logs to FastCGI and database errors."
categories:
  - docker
tags:
  - docker
  - nginx
  - php-fpm
  - mariadb
  - troubleshooting
  - bash
  - english
image:
  path: /assets/img/posts/lab-fix-broken-docker-deploy-mariadb-php-fpm-nginx/cover.png
toc: true
comments: true
lang: en
lab:
  level: "Intermediate"
  durasi: "45–60 minutes"
  lang: "en"
  pair: ""
render_with_liquid: false
---
<section class="lab-card" data-lang="en" aria-label="Lab summary">
<div class="lab-card__kicker">What you'll build</div>
<p class="lab-card__result">A broken three-container deployment script becomes idempotent and serves data from MariaDB through PHP-FPM and nginx.</p>
<ul class="lab-stats"><li><span>Level</span><b>Intermediate</b></li><li><span>Duration</span><b>45–60 minutes</b></li><li><span>Cost</span><b>USD 0 (runs locally)</b></li><li><span>Region</span><b>Local (Docker)</b></li></ul>
<div class="lab-actions"><a class="lab-btn" href="#step-1">Jump to the steps ↓</a></div>
</section>

> **Summary**
>
> - **Problem:** A small online bookstore deploys its catalog page with a Bash script that starts MariaDB, a PHP-FPM app, and nginx in Docker. The script is broken in several places, and the page never loads.
> - **Solution:** Run the script, read each failure (`docker ps -a`, `docker logs`, HTTP response), fix one cause at a time, and finish with an idempotent script that waits for the database.
> - **Evidence:** `curl localhost:8080` returns `Books in catalog: 3`, the script can be re-run safely, and a stopped database produces a clear error instead of a hang.
{: .prompt-info }

Broken deployments rarely fail with one clear error. They fail in layers: the image does not build, then a container exits, then two containers cannot find each other, then the web server reaches the application but the application cannot find its file, and finally the application cannot reach its database. Each layer hides the next one until it is fixed.

This lab gives you a deliberately broken project and walks through fixing it the way you would in production: read everything first, change one thing at a time, and prove each fix with evidence.

## Architecture

A request travels through three containers on one Docker network:

| Hop | From → to | How | Typical failure |
|---|---|---|---|
| 1 | Client → **nginx** (`web`) | published port `8080:80` | `connection refused` from `curl` |
| 2 | nginx → **PHP-FPM** (`app`) | FastCGI to `app:9000` | **502 Bad Gateway**, or nginx exits with `host not found in upstream` |
| 3 | PHP-FPM finds the script | same file path inside `app` and `web` | **`File not found.`** with `Primary script unknown` in the log |
| 4 | PHP → **MariaDB** (`db`) | TCP to `db:3306` using the container name | `Database error: …` from the page |

Think of it as a restaurant. nginx is the waiter, PHP-FPM is the cook, and MariaDB is the pantry. The waiter can only hand orders to a cook he can find (hop 2). The cook can only cook a dish whose recipe is on his shelf (hop 3). And the cook can only use ingredients if he has the pantry key and the pantry is open (hop 4).

## Prerequisites

- Docker Engine 24 or newer, or Docker Desktop, and permission to run `docker` without `sudo`.
- `curl` and a text editor (`nano` is enough).
- About 600 MB of disk space for the three images.
- Port 8080 free on your machine. If it is not, change `APP_PORT` in step 1.

## Steps

<ol class="lab-steps" aria-label="Step map"><li><a href="#step-1">Create the broken project</a></li><li><a href="#step-2">Read everything before running anything</a></li><li><a href="#step-3">Run the script and fix the build</a></li><li><a href="#step-4">Find out why the database container exits</a></li><li><a href="#step-5">Make the script safe to re-run</a></li><li><a href="#step-6">Put the containers on one network</a></li><li><a href="#step-7">Fix &quot;File not found.&quot;</a></li><li><a href="#step-8">Install the missing PHP extension</a></li><li><a href="#step-9">Fix the database connection</a></li><li><a href="#step-10">Wait for the database instead of sleeping</a></li><li><a href="#step-11">The fixed script</a></li></ol>


### 1. Create the broken project
{: #step-1 }

Create a working directory and the five files of the project. Every bug in this lab lives somewhere in these files.

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~</span><em>bash</em></div><div class="lab-term__body"><span class="ln">APP_PORT=8080</span><span class="ln">mkdir&#32;-p&#32;~/catalog-deploy/{app,nginx,sql}&#32;&amp;&amp;&#32;cd&#32;~/catalog-deploy</span><span class="ln"></span><span class="ln">cat&#32;&gt;&#32;deploy.sh&#32;&lt;&lt;EOF</span><span class="ln"><span class="c">#!/bin/bash</span></span><span class="ln"><span class="p">#</span>&#32;Deploys&#32;the&#32;catalog&#32;stack:&#32;MariaDB,&#32;the&#32;PHP-FPM&#32;app,&#32;and&#32;nginx.</span><span class="ln">DB_PASS=bookshelf</span><span class="ln">APP_PORT=${APP_PORT}</span><span class="ln"></span><span class="ln">docker&#32;build&#32;-t&#32;catalog-app&#32;./src</span><span class="ln">docker&#32;run&#32;--name&#32;db&#32;\\</span><span class="ln">&#32;&#32;-e&#32;MARIADB_DATABASE=catalog&#32;-e&#32;MARIADB_USER=shop&#32;-e&#32;MARIADB_PASSWORD=\$DB_PASS&#32;\\</span><span class="ln">&#32;&#32;-v&#32;\$PWD/sql:/docker-entrypoint-initdb.d&#32;mariadb:11.4</span><span class="ln">docker&#32;run&#32;-d&#32;--name&#32;app&#32;catalog-app</span><span class="ln">docker&#32;run&#32;-d&#32;--name&#32;web&#32;-p&#32;\$APP_PORT:80&#32;\\</span><span class="ln">&#32;&#32;-v&#32;\$PWD/nginx/default.conf:/etc/nginx/conf.d/default.conf&#32;nginx:1.27-alpine</span><span class="ln">EOF</span><span class="ln"></span><span class="ln">cat&#32;&gt;&#32;app/Dockerfile&#32;&lt;&lt;'EOF'</span><span class="ln">FROM&#32;php:8.3-fpm-alpine</span><span class="ln">COPY&#32;index.php&#32;/var/www/html/</span><span class="ln">EOF</span><span class="ln"></span><span class="ln">cat&#32;&gt;&#32;app/index.php&#32;&lt;&lt;'EOF'</span><span class="ln">&lt;?php</span><span class="ln">try&#32;{</span><span class="ln">&#32;&#32;&#32;&#32;$db&#32;=&#32;new&#32;mysqli('localhost',&#32;'shop',&#32;'b00kshelf',&#32;'catalog');</span><span class="ln">&#32;&#32;&#32;&#32;$n&#32;=&#32;$db-&gt;query('SELECT&#32;COUNT(*)&#32;AS&#32;n&#32;FROM&#32;books')-&gt;fetch_assoc()['n'];</span><span class="ln">&#32;&#32;&#32;&#32;echo&#32;&quot;Books&#32;in&#32;catalog:&#32;$n\n&quot;;</span><span class="ln">}&#32;catch&#32;(mysqli_sql_exception&#32;$e)&#32;{</span><span class="ln">&#32;&#32;&#32;&#32;http_response_code(500);</span><span class="ln"><span class="bad">&#32;&#32;&#32;&#32;echo&#32;'Database&#32;error:&#32;'&#32;.&#32;$e-&gt;getMessage()&#32;.&#32;&quot;\n&quot;;</span></span><span class="ln">}</span><span class="ln">EOF</span><span class="ln"></span><span class="ln">cat&#32;&gt;&#32;nginx/default.conf&#32;&lt;&lt;'EOF'</span><span class="ln">server&#32;{</span><span class="ln">&#32;&#32;&#32;&#32;listen&#32;80;</span><span class="ln">&#32;&#32;&#32;&#32;root&#32;/var/www/html;</span><span class="ln">&#32;&#32;&#32;&#32;index&#32;index.php;</span><span class="ln"></span><span class="ln">&#32;&#32;&#32;&#32;location&#32;~&#32;\.php$&#32;{</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;&#32;&#32;include&#32;fastcgi_params;</span><span class="ln">&#32;&#32;&#32;&#32;&#32;&#32;&#32;&#32;fastcgi_pass&#32;app:9000;</span><span class="ln">&#32;&#32;&#32;&#32;}</span><span class="ln">}</span><span class="ln">EOF</span><span class="ln"></span><span class="ln">cat&#32;&gt;&#32;sql/01-catalog.sql&#32;&lt;&lt;'EOF'</span><span class="ln">CREATE&#32;TABLE&#32;books&#32;(id&#32;INT&#32;AUTO_INCREMENT&#32;PRIMARY&#32;KEY,&#32;title&#32;VARCHAR(200)&#32;NOT&#32;NULL);</span><span class="ln">INSERT&#32;INTO&#32;books&#32;(title)&#32;VALUES&#32;('Linux&#32;Basics'),&#32;('Networking&#32;101'),&#32;('Intro&#32;to&#32;Containers');</span><span class="ln">EOF</span><span class="ln"></span><span class="ln">find&#32;.&#32;-type&#32;f&#32;&#124;&#32;sort</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">./app/Dockerfile</span><span class="ln">./app/index.php</span><span class="ln">./deploy.sh</span><span class="ln">./nginx/default.conf</span><span class="ln">./sql/01-catalog.sql</span></div></div>
</div></details>

**Why:** Having the whole project in files you created yourself means you can always compare your fix with the original. `git init && git add -A && git commit -m broken` here is a good habit if you want a clean diff at the end.

### 2. Read everything before running anything
{: #step-2 }

Read the script with line numbers, then its dependencies.

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">cat&#32;-n&#32;deploy.sh</span><span class="ln">cat&#32;app/Dockerfile&#32;nginx/default.conf&#32;app/index.php</span></div></div>

Write down what looks suspicious before you run it. A careful read of these five files already raises several questions:

| File | Observation | Question to verify |
|---|---|---|
| `deploy.sh` line 6 | builds from `./src` | the Dockerfile is in `./app` |
| `deploy.sh` lines 7–9 | no `-d`, no root password option | will MariaDB start, and will the script block? |
| `deploy.sh` | no `--network` | can `web` reach `app` and `app` reach `db` by name? |
| `default.conf` | no `SCRIPT_FILENAME` | does PHP-FPM know which file to run? |
| `index.php` | host `localhost`, password `b00kshelf` | is that the database container, and the same password as `DB_PASS`? |
| `Dockerfile` | only copies the file | does the PHP image include the `mysqli` extension? |

**Why:** Running a broken script first creates side effects (half-started containers, volumes, names in use). A two-minute read gives you hypotheses, and each later error either confirms or rejects one of them.

### 3. Run the script and fix the build
{: #step-3 }

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln"><span class="bad">bash:&#32;./deploy.sh:&#32;Permission&#32;denied</span></span></div></div>
</div></details>

A file created with `cat >` is not executable. Make it executable, then run it with `bash -x` so every command is printed before it runs:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">chmod&#32;+x&#32;deploy.sh</span><span class="ln">bash&#32;-x&#32;./deploy.sh&#32;2&gt;&amp;1&#32;&#124;&#32;head&#32;-5</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">+&#32;DB_PASS=bookshelf</span><span class="ln">+&#32;APP_PORT=8080</span><span class="ln">+&#32;docker&#32;build&#32;-t&#32;catalog-app&#32;./src</span><span class="ln"><span class="bad">ERROR:&#32;failed&#32;to&#32;build:&#32;unable&#32;to&#32;prepare&#32;context:&#32;path&#32;&quot;./src&quot;&#32;not&#32;found</span></span></div></div>
</div></details>

Older Docker versions print the same message without the `ERROR: failed to build:` prefix.

The build context points to a directory that does not exist. Fix line 6:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">sed&#32;-i.bak&#32;'s#docker&#32;build&#32;-t&#32;catalog-app&#32;./src#docker&#32;build&#32;-t&#32;catalog-app&#32;./app#'&#32;deploy.sh</span><span class="ln">grep&#32;-n&#32;&quot;docker&#32;build&quot;&#32;deploy.sh</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">6:docker&#32;build&#32;-t&#32;catalog-app&#32;./app</span></div></div>
</div></details>

On macOS, `sed -i` needs an explicit backup suffix as written here (`-i.bak`); the same command works on Linux.

### 4. Find out why the database container exits
{: #step-4 }

Run the script again, then look at all containers, including stopped ones:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh</span><span class="ln">docker&#32;ps&#32;-a&#32;--format&#32;'table&#32;{{.Names}}\t{{.Status}}'</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">NAMES&#32;&#32;&#32;&#32;&#32;STATUS</span><span class="ln">web&#32;&#32;&#32;&#32;&#32;&#32;&#32;Exited&#32;(1)&#32;3&#32;seconds&#32;ago</span><span class="ln">app&#32;&#32;&#32;&#32;&#32;&#32;&#32;Up&#32;4&#32;seconds</span><span class="ln">db&#32;&#32;&#32;&#32;&#32;&#32;&#32;&#32;Exited&#32;(1)&#32;6&#32;seconds&#32;ago</span></div></div>
</div></details>

Two containers exited. Start with the one everything depends on, the database:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">docker&#32;logs&#32;db&#32;2&gt;&amp;1&#32;&#124;&#32;tail&#32;-3</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln"><span class="bad">[ERROR]&#32;[Entrypoint]:&#32;Database&#32;is&#32;uninitialized&#32;and&#32;password&#32;option&#32;is&#32;not&#32;specified</span></span><span class="ln">&#9;You&#32;need&#32;to&#32;specify&#32;one&#32;of&#32;MARIADB_ROOT_PASSWORD,&#32;MARIADB_ROOT_PASSWORD_HASH,&#32;MARIADB_ALLOW_EMPTY_ROOT_PASSWORD&#32;and&#32;MARIADB_RANDOM_ROOT_PASSWORD</span></div></div>
</div></details>

The official MariaDB image refuses to initialize a new data directory without a decision about the root password. Add `MARIADB_ROOT_PASSWORD`, and add `-d` so that the script does not stay attached to the database once it starts successfully. Open the script with `nano deploy.sh` and change the `db` command to:

```bash
docker run -d --name db \
  -e MARIADB_ROOT_PASSWORD=rootpass \
  -e MARIADB_DATABASE=catalog -e MARIADB_USER=shop -e MARIADB_PASSWORD=$DB_PASS \
  -v $PWD/sql:/docker-entrypoint-initdb.d mariadb:11.4
```

**Why:** Without `-d`, `docker run` keeps the script attached to the container's output, and the next commands never run while the database is healthy. The bug was hidden only because the container crashed immediately.

### 5. Make the script safe to re-run
{: #step-5 }

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;2&gt;&amp;1&#32;&#124;&#32;grep&#32;-m1&#32;Conflict</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln"><span class="bad">docker:&#32;Error&#32;response&#32;from&#32;daemon:&#32;Conflict.&#32;The&#32;container&#32;name&#32;&quot;/db&quot;&#32;is&#32;already&#32;in&#32;use&#32;by&#32;container&#32;&quot;3f2a9c…&quot;.&#32;You&#32;have&#32;to&#32;remove&#32;(or&#32;rename)&#32;that&#32;container&#32;to&#32;be&#32;able&#32;to&#32;reuse&#32;that&#32;name.</span></span></div></div>
</div></details>

The container ID will be different on your machine.

The previous run left containers behind. A deployment script should produce the same result no matter how many times it runs. Add this right after the variables in `deploy.sh`:

```bash
docker rm -f db app web 2>/dev/null || true
```

<code>&#124;&#124; true</code> keeps the script going on the first run, when there is nothing to remove.

### 6. Put the containers on one network
{: #step-6 }

Run the script again and check nginx:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null</span><span class="ln">docker&#32;logs&#32;web&#32;2&gt;&amp;1&#32;&#124;&#32;tail&#32;-1</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">nginx:&#32;[emerg]&#32;host&#32;not&#32;found&#32;in&#32;upstream&#32;&quot;app:9000&quot;&#32;in&#32;/etc/nginx/conf.d/default.conf:8</span></div></div>
</div></details>

nginx resolves `fastcgi_pass app:9000` when it starts, and stops if the name does not resolve. Containers on Docker's **default** bridge network cannot resolve each other by name; a **user-defined** network has built-in DNS for container names.

Add the network creation after the cleanup line, and `--network catalog-net` to all three `docker run` commands:

```bash
docker network create catalog-net 2>/dev/null || true
```

```bash
docker run -d --name db --network catalog-net \
docker run -d --name app --network catalog-net catalog-app
docker run -d --name web --network catalog-net -p $APP_PORT:80 \
```

Confirm that name resolution works from inside the nginx container:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null</span><span class="ln">docker&#32;exec&#32;web&#32;getent&#32;hosts&#32;app</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output (the IP will differ)</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">172.18.0.3&#32;&#32;&#32;&#32;&#32;&#32;&#32;&#32;app</span></div></div>
</div></details>

### 7. Fix "File not found."
{: #step-7 }

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">curl&#32;-s&#32;-o&#32;/dev/null&#32;-w&#32;&quot;%{http_code}\n&quot;&#32;localhost:8080/</span><span class="ln">curl&#32;-s&#32;localhost:8080/index.php</span><span class="ln">docker&#32;logs&#32;web&#32;2&gt;&amp;1&#32;&#124;&#32;grep&#32;-m1&#32;&quot;Primary&#32;script&quot;</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>3 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">404</span><span class="ln">File&#32;not&#32;found.</span><span class="ln">…&#32;FastCGI&#32;sent&#32;in&#32;stderr:&#32;&quot;Primary&#32;script&#32;unknown&quot;&#32;while&#32;reading&#32;response&#32;header&#32;from&#32;upstream&#32;…</span></div></div>
</div></details>

Two separate problems hide behind these responses:

1. **`/` returns 404 from nginx.** The `index index.php` directive only works if nginx can see `index.php` in its own `root`. The nginx container has no `/var/www/html` at all.
2. **`/index.php` returns `File not found.` from PHP-FPM.** nginx forwarded the request, but never told PHP-FPM which file to execute. `fastcgi_params` does not set `SCRIPT_FILENAME`, so PHP-FPM reports `Primary script unknown`.

Add the missing parameter to `nginx/default.conf`:

```nginx
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass app:9000;
    }
```

`$document_root$fastcgi_script_name` becomes `/var/www/html/index.php`, a path that must exist **inside the PHP-FPM container**. Then make the code visible to nginx at the same path by mounting it read-only in the `web` command:

```bash
docker run -d --name web --network catalog-net -p $APP_PORT:80 \
  -v $PWD/app:/var/www/html:ro \
  -v $PWD/nginx/default.conf:/etc/nginx/conf.d/default.conf nginx:1.27-alpine
```

Validate the configuration before relying on it:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null</span><span class="ln">docker&#32;exec&#32;web&#32;nginx&#32;-t</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">nginx:&#32;the&#32;configuration&#32;file&#32;/etc/nginx/nginx.conf&#32;syntax&#32;is&#32;ok</span><span class="ln">nginx:&#32;configuration&#32;file&#32;/etc/nginx/nginx.conf&#32;test&#32;is&#32;successful</span></div></div>
</div></details>

### 8. Install the missing PHP extension
{: #step-8 }

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">curl&#32;-s&#32;localhost:8080/&#32;&#124;&#32;head&#32;-3</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">&lt;br&#32;/&gt;</span><span class="ln"><span class="bad">&lt;b&gt;Fatal&#32;error&lt;/b&gt;:&#32;&#32;Uncaught&#32;Error:&#32;Class&#32;&quot;mysqli&quot;&#32;not&#32;found&#32;in&#32;/var/www/html/index.php:3</span></span></div></div>
</div></details>

The official `php` images ship with a minimal set of extensions; database drivers are added with the helper script the image provides. Update `app/Dockerfile`:

```dockerfile
FROM php:8.3-fpm-alpine
RUN docker-php-ext-install mysqli
COPY index.php /var/www/html/
```

Rebuild by re-running the script (it calls `docker build` every time), then confirm the extension is loaded:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null</span><span class="ln">docker&#32;exec&#32;app&#32;php&#32;-m&#32;&#124;&#32;grep&#32;-i&#32;mysqli</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">mysqli</span></div></div>
</div></details>

### 9. Fix the database connection
{: #step-9 }

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">curl&#32;-s&#32;localhost:8080/</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln"><span class="bad">Database&#32;error:&#32;No&#32;such&#32;file&#32;or&#32;directory</span></span></div></div>
</div></details>

For the `mysqli` client, the host `localhost` means "connect through a local Unix socket", and inside the `app` container there is no database socket. The database lives in another container whose name is `db`. Change the host to `db`, and stop hardcoding the password: read it from the environment instead.

```php
    $db = new mysqli('db', 'shop', getenv('DB_PASS'), 'catalog');
```

Pass the variable to the `app` container in `deploy.sh`:

```bash
docker run -d --name app --network catalog-net -e DB_PASS="$DB_PASS" catalog-app
```

Re-run and test:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null</span><span class="ln">sleep&#32;20</span><span class="ln">curl&#32;-s&#32;localhost:8080/</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">Books&#32;in&#32;catalog:&#32;3</span></div></div>
</div></details>

If you saw `Access denied for user 'shop'@'172.18.0.3' (using password: YES)` before this change, that was the second bug in the same line: the hardcoded password `b00kshelf` never matched `DB_PASS=bookshelf`.

### 10. Wait for the database instead of sleeping
{: #step-10 }

Remove the `sleep 20` and request the page immediately after a fresh deployment:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&gt;/dev/null&#32;&amp;&amp;&#32;curl&#32;-s&#32;localhost:8080/</span></div></div>

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln"><span class="bad">Database&#32;error:&#32;Connection&#32;refused</span></span></div></div>
</div></details>

On first start, the MariaDB entrypoint initializes the data directory and runs the SQL files with networking disabled, so for several seconds the container is "Up" but not accepting TCP connections. The script must wait for readiness, not for the container to exist. The MariaDB image includes a `healthcheck.sh` script for exactly this. Add this loop after the `db` command:

```bash
echo "Waiting for MariaDB..."
until docker exec db healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; do
  sleep 2
done
```

### 11. The fixed script
{: #step-11 }

After all fixes, `deploy.sh` reads:

```bash
#!/bin/bash
# Deploys the catalog stack: MariaDB, the PHP-FPM app, and nginx.
set -euo pipefail
cd "$(dirname "$0")"

DB_PASS=bookshelf
APP_PORT=8080

docker rm -f db app web 2>/dev/null || true
docker network create catalog-net 2>/dev/null || true

docker build -t catalog-app ./app

docker run -d --name db --network catalog-net \
  -e MARIADB_ROOT_PASSWORD=rootpass \
  -e MARIADB_DATABASE=catalog -e MARIADB_USER=shop -e MARIADB_PASSWORD="$DB_PASS" \
  -v "$PWD/sql:/docker-entrypoint-initdb.d" mariadb:11.4

echo "Waiting for MariaDB..."
until docker exec db healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; do
  sleep 2
done

docker run -d --name app --network catalog-net -e DB_PASS="$DB_PASS" catalog-app

docker run -d --name web --network catalog-net -p "$APP_PORT:80" \
  -v "$PWD/app:/var/www/html:ro" \
  -v "$PWD/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro" nginx:1.27-alpine

echo "Deployed: http://localhost:$APP_PORT/"
```

Three changes make it more robust than a list of fixes:

- `set -euo pipefail` stops the script at the first failing command instead of starting nginx in front of a broken build.
- `cd "$(dirname "$0")"` makes `$PWD` the project directory, so the script works no matter where it is called from.
- Quoting (`"$PWD/sql:…"`) keeps paths with spaces from splitting into several arguments.

## Verification

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">./deploy.sh&#32;&amp;&amp;&#32;curl&#32;-s&#32;-w&#32;&quot;HTTP&#32;%{http_code}\n&quot;&#32;localhost:8080/</span><span class="ln">./deploy.sh&#32;&gt;/dev/null&#32;&amp;&amp;&#32;curl&#32;-s&#32;localhost:8080/</span><span class="ln">docker&#32;port&#32;db</span><span class="ln">docker&#32;stop&#32;db&#32;&gt;/dev/null&#32;&amp;&amp;&#32;curl&#32;-s&#32;-w&#32;&quot;HTTP&#32;%{http_code}\n&quot;&#32;localhost:8080/</span><span class="ln">docker&#32;start&#32;db&#32;&gt;/dev/null</span></div></div>

| Test | Scenario | Expected result |
|---|---|---|
| 1 | Fresh deployment, request `/` | `Books in catalog: 3`, `HTTP 200`: Succeeded |
| 2 | Run the script a second time | no `Conflict` error, same page: Succeeded |
| 3 | `docker port db` | empty: MariaDB is reachable only inside `catalog-net`, not from the host |
| 4 | Stop the database, request `/` | `Database error: …` with `HTTP 500`, returned immediately instead of hanging |

## Troubleshooting

| Symptom | Meaning | Check |
|---|---|---|
| Container `Exited (1)` | it failed during startup | `docker logs <name>` |
| `Conflict. The container name … is already in use` | a container from an earlier run still exists | `docker rm -f <name>` at the start of the script |
| `host not found in upstream` | nginx cannot resolve the PHP container | same user-defined network for both |
| **502 Bad Gateway** | nginx resolved PHP-FPM but cannot connect | `fastcgi_pass` host and port, is `app` running? |
| `File not found.` + `Primary script unknown` | PHP-FPM does not know or cannot see the file | `SCRIPT_FILENAME`, code at the same path in `app` |
| nginx 404 on `/` | nginx cannot see `index.php` in its `root` | mount the code into `web` too |
| `Class "mysqli" not found` | extension not installed | `docker-php-ext-install mysqli`, rebuild |
| `No such file or directory` (database) | host `localhost` means local socket | use the container name `db` |
| `Connection refused` (database) | database not ready yet | wait with `healthcheck.sh` |
| `Access denied for user` | user or password mismatch | compare `MARIADB_*` variables with the app's credentials |
| SQL file changes are ignored | init scripts run only on an empty data directory | remove the container (and its volume) to re-initialize |

## Cost and cleanup

Everything runs locally, so there is no cloud cost. Remove the lab resources when you are done:

<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>you@laptop · ~/catalog-deploy</span><em>bash</em></div><div class="lab-term__body"><span class="ln">docker&#32;rm&#32;-f&#32;db&#32;app&#32;web</span><span class="ln">docker&#32;network&#32;rm&#32;catalog-net</span><span class="ln">docker&#32;rmi&#32;catalog-app</span><span class="ln">docker&#32;volume&#32;prune&#32;-f</span></div></div>

`docker volume prune -f` removes **all** unused anonymous volumes, including the one MariaDB created for its data. Skip it if you have other stopped containers whose data you want to keep.

## What I learned

- Read before running: most of the bugs in this lab were visible in the files before the first command.
- `docker ps -a` and `docker logs` answer "did it start, and if not, why?" for every container.
- Containers talk to each other by name only on a user-defined network.
- In an nginx + PHP-FPM setup, "File not found." almost always means a path mismatch or a missing `SCRIPT_FILENAME`, not a missing file on your laptop.
- "Container is running" and "service is ready" are different states; deployment scripts must wait for the second one.

<section class="lab-quiz" aria-label="Quiz">
<div class="lab-quiz__head"><strong>Check your understanding</strong><span>3 questions</span><span class="lab-quiz__score">0/3</span></div>
<div class="lab-q"><p>1. nginx exits immediately with <code>host not found in upstream &quot;app:9000&quot;</code>. What is the most likely cause?</p><button type="button">PHP-FPM listens on a Unix socket</button><button type="button" data-right="1">nginx and the PHP container are not on the same user-defined network</button><button type="button"><code>SCRIPT_FILENAME</code> is missing</button><div class="lab-q__why">nginx resolves upstream names at startup. Container names resolve only on user-defined networks, so on the default bridge the name <code>app</code> does not exist for nginx.</div></div>
<div class="lab-q"><p>2. A request to <code>/index.php</code> returns <code>File not found.</code> and the nginx log shows <code>Primary script unknown</code>. Where is the problem?</p><button type="button">the published port</button><button type="button">the MariaDB credentials</button><button type="button" data-right="1">the script path sent to PHP-FPM (<code>SCRIPT_FILENAME</code>) or the file's location inside the PHP container</button><div class="lab-q__why">nginx reached PHP-FPM, but PHP-FPM could not find the file it was asked to run. Either the parameter is missing or the path does not exist inside the PHP container.</div></div>
<div class="lab-q"><p>3. The PHP app connects to <code>localhost</code> and gets <code>No such file or directory</code>. What should the host be?</p><button type="button" data-right="1">the database container's name, for example <code>db</code></button><button type="button"><code>127.0.0.1</code></button><button type="button">the host machine's public IP</button><div class="lab-q__why">Each container has its own network namespace. <code>localhost</code> and <code>127.0.0.1</code> both point to the PHP container itself; the database is reachable by its container name on the shared network.</div></div>
</section>

## References

- [Docker Hub: MariaDB official image (environment variables, initialization scripts, healthcheck.sh)](https://hub.docker.com/_/mariadb)
- [MariaDB docs: Using healthcheck.sh](https://mariadb.com/kb/en/using-healthcheck-sh/)
- [Docker Hub: PHP official image (docker-php-ext-install)](https://hub.docker.com/_/php)
- [nginx docs: ngx_http_fastcgi_module](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html)
- [Docker docs: Bridge network driver (user-defined vs default bridge)](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker docs: docker container run](https://docs.docker.com/reference/cli/docker/container/run/)
- [PHP manual: mysqli::__construct](https://www.php.net/manual/en/mysqli.construct.php)

<!-- lab-next:start -->
<section class="lab-next" aria-label="Next lab"><div class="lab-next__kicker">Next lab</div><div class="lab-next__grid"><a class="lab-next__card" href="/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/"><span class="lab-next__img" style="background-image:url('/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/cover.png')" aria-hidden="true"></span><span class="lab-next__body"><span class="lab-next__title">Observe CloudFront usage and audit S3 content changes with CloudTrail</span><span class="lab-next__meta">Intermediate · 60–90 minutes</span><span class="lab-next__go">Start the lab →</span></span></a><a class="lab-next__card" href="/posts/cloudwatch-lab-a-single-cross-region-capacity-dashboard-with-metric-math/"><span class="lab-next__img" style="background-image:url('/assets/img/posts/cloudwatch-lab-a-single-cross-region-capacity-dashboard-with-metric-math/cover.png')" aria-hidden="true"></span><span class="lab-next__body"><span class="lab-next__title">CloudWatch Lab: A Single Cross-Region Capacity Dashboard with Metric Math</span><span class="lab-next__meta">Intermediate · 35–50 minutes</span><span class="lab-next__go">Start the lab →</span></span></a></div></section>
<!-- lab-next:end -->
