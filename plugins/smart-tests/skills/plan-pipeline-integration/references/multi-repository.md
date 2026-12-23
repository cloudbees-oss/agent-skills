# Many repositories and shared environments

Adapt these POSIX `sh` scripts. They were tested on Alpine and Debian with a stub in
place of the CLI, not with a live workspace. Two rules hold for all of them:

- Every problem goes to `problems.txt`, and the script's last command fails if there is one. Run the script in a guarded
  step, so that this shows a warning and never stops a build, a deployment, or a test.
- `subset` runs only if `trusted.txt` says `yes`. Anything else, including a script that didn't run, means the full suite.

## Look up commits and record the pieces

Run this in the job that assembles or tests the artifact. It needs two files:

- `pieces.tsv`: one `NAME VERSION REPOSITORY_URL` line per piece, written from the manifest. `NAME` is the
  repository's name. The plan must show the command that writes the file. If the manifest names the product version,
  check that it is the version under test, because a reused workspace can hold an old manifest.
- `expected.txt`: the name of every repository that the report says to record, one per line, kept in version control.
  It catches a piece that disappeared from the manifest. Pieces left out on purpose are not in it.

```sh
export SMART_TESTS_REPORT_ERROR=1 GIT_TERMINAL_PROMPT=0   # fail instead of waiting for a password
rm -f trusted.txt; : > problems.txt; : > resolved.tsv
problem() { echo "SMART TESTS PROBLEM: $1" | tee -a problems.txt; }

# "|| [ -n ... ]" keeps a last line that has no newline
while read -r name version url || [ -n "$name" ]; do
  [ -n "$name" ] || continue
  # Here, each version is a Git tag. If the manifest has the hash, read it into $hash instead
  hash=$(git ls-remote "$url" "refs/tags/$version" "refs/tags/$version^{}" < /dev/null | tail -n 1 | cut -f1)
  echo "$hash" | grep -Eqx '[0-9a-f]{40}' || { problem "no full commit hash for $name $version"; continue; }
  old=$(awk -v n="$name" '$1 == n { print $2 }' resolved.tsv)
  [ "$old" != "$hash" ] || continue
  [ -z "$old" ] || { problem "$name has two commits, $old and $hash"; continue; }
  echo "$name $hash $url" >> resolved.tsv
done < pieces.tsv
while read -r name || [ -n "$name" ]; do
  [ -z "$name" ] || cut -d' ' -f1 resolved.tsv | grep -qxF "$name" || problem "$name is expected but has no commit"
done < expected.txt
[ -s expected.txt ] || problem "expected.txt is missing or empty"

set --
while read -r name hash url; do set -- "$@" --commit "$name=$hash"; done < resolved.tsv
# Without any --commit, the CLI would record the current directory instead
[ $# -eq 0 ] || smart-tests record build --build "pieces-$BUILD_NUMBER" --branch "$BRANCH" --no-commit-collection "$@" \
  || problem "pieces build not recorded"
```

Then record the combined build with `--component "pieces=pieces-$BUILD_NUMBER"` and the session, each with
`|| problem "..."`, and finish the script with:

```sh
[ -s problems.txt ] || echo yes > trusted.txt
[ ! -s problems.txt ]
```

Until `subset` is on, a build with problems is still worth recording. The failed step shows that it is incomplete.

**If the tests run in another job,** publish `trusted.txt` next to the artifact, with the build name as its content instead
of `yes`. Delete old copies first, also in the directory that gets packed. The test job trusts the build only if the
content is the build name it uses. A missing file means no.

## Send the history

The server needs the commits themselves, not only the hashes. This is the slow part, especially from a self-hosted Git
server.

- **Record first.** Always run `record build` (and `record deployment`) before sending history, so that slow history
  can't stop them from being recorded.
- **When.** Until `subset` is on: one scheduled job, or a parallel branch beside the tests. A step between
  `record session` and the tests delays them. Once `subset` is on: in the script above, after `record build` and before
  `trusted.txt` is written, because a commit that the server doesn't have counts as unchanged. The rollout step that
  turns on `subset` must say so: `trusted.txt` doesn't cover history that is sent elsewhere.
- **In a CD job,** record the build and the deployment right after the deploy, but send the history after the job's last
  existing step, so that checks of a live deployment don't wait for it.
- **Credential.** Show it in the snippet, and say to remove it if every repository is public.
- **What was sent.** Keep `sent.txt` between runs, for example as a build artifact. If it can't be read, start empty.
- If several runs test the same versions, send the history from one of them.
- Reuse a mirror on a persistent disk if there is one. Agents created for each run start empty. Don't use
  `--filter=blob:none`, because the changes can't be read.
- Don't run this loop under another `timeout` command. A nested one can leave a clone running. So when the loop is inside
  the lookup script, start that script with plain `sh`, without `$limit`. Move the `limit=` line to its top, put `$limit`
  before every `git ls-remote` and `smart-tests` command, and lower 1800 to what the job can spare. Record the session
  before the loop.

This is the complete script for a separate job or branch. Inside the lookup script, leave out the first three lines and
the last one.

```sh
export SMART_TESTS_REPORT_ERROR=1 GIT_TERMINAL_PROMPT=0
: > problems.txt
problem() { echo "SMART TESTS PROBLEM: $1" | tee -a problems.txt; }
[ -s resolved.tsv ] || problem "resolved.tsv is missing or empty"
limit=; timeout 5 true 2>/dev/null && limit="timeout 300"
end=$(($(date +%s) + 1800))
touch sent.txt
while read -r name hash url; do
  ! grep -qxF "$name $hash" sent.txt || continue
  [ "$(date +%s)" -lt "$end" ] || { problem "out of time before the history of $name"; break; }
  dir=$(mktemp -d)
  # The checkout matters: only commits reachable from HEAD are sent, and a release may not be on the default branch
  $limit git clone --quiet "$url" "$dir" < /dev/null \
    && git -C "$dir" checkout --quiet "$hash" \
    && $limit smart-tests record commit --name "$name" --source "$dir" --max-days 90 < /dev/null \
    && echo "$name $hash" >> sent.txt \
    || problem "history of $name not sent"
  rm -rf "$dir"
done < resolved.tsv
[ ! -s problems.txt ]
```

## Record a bulk deploy

In a CD step that may fail without failing the job, with one time limit. `services.txt` lists the services with recorded
builds. `running.txt` has `SERVICE VERSION` lines from the live state, such as `helm list`.

```sh
missing=0
while read -r service || [ -n "$service" ]; do
  [ -n "$service" ] || continue
  version=$(awk -v s="$service" '$1 == s { print $2 }' running.txt)
  smart-tests record deployment --environment staging --service "$service" --build "$service-$version" \
    < /dev/null > deployment.log 2>&1 || true
  grep -q "now points to build" deployment.log || { echo "NOT RECORDED: $service $version"; missing=$((missing + 1)); }
done < services.txt
[ "$missing" -eq 0 ] && [ -s services.txt ]
```

If the CD job also records the builds, it does so just before, with `--build "$service-$version"` and one `--commit`.

## Check a shared environment before trusting it

If `record deployment` fails once, the environment keeps the previous version, and `record build --include-environment`
still succeeds with it. So the test job compares the two. It reads `running.txt` from the environment itself, such as
`helm list` or a version endpoint, not from the CD job's variables. `record build` prints the versions it used:

```sh
smart-tests record build --build "staging-$BUILD_NUMBER" --branch "$BRANCH" --source e2e=. \
  --include-environment staging > build.log 2>&1 || problem "combined build not recorded"
cat build.log
while read -r service version || [ -n "$service" ]; do
  [ -z "$service" ] || grep -qxF "  - $service -> $service-$version" build.log \
    || problem "$service $version is running, but Smart Tests has another version"
done < running.txt
[ "$(grep -c '^  - ' build.log)" -eq "$(grep -c . running.txt)" ] || problem "the list of services differs"
[ -s running.txt ] || problem "running.txt is missing or empty"
```

If the running versions can't be read, don't turn on `subset` for that environment.

## Use the result

```sh
if [ "$SMART_TESTS_TRUSTED" = yes ] && smart-tests subset ... > subset.txt && [ -s subset.txt ]; then
  echo "running the selected tests"   # pass subset.txt to the test tool
else
  echo "running all tests"            # today's command, unchanged
fi
```
