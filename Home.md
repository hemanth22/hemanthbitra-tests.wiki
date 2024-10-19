Welcome to the hemanthbitra-tests wiki!

Create a commit-msg file using below command
```
cd .git/hooks/
touch commit-msg
chmod +x commit-msg
```
Below is the script for commit-msg
```bash
#!/bin/sh
#
# An example hook script to check the commit log message.
# Called by "git commit" with one argument, the name of the file
# that has the commit message.  The hook should exit with non-zero
# status after issuing an appropriate message if it wants to stop the
# commit.  The hook is allowed to edit the commit message file.
#
# To enable this hook, rename this file to "commit-msg".

# Uncomment the below to add a Signed-off-by line to the message.
# Doing this in a hook is a bad idea in general, but the prepare-commit-msg
# hook is more suited to it.
#
# SOB=$(git var GIT_AUTHOR_IDENT | sed -n 's/^\(.*>\).*$/Signed-off-by: \1/p')
# grep -qs "^$SOB" "$1" || echo "$SOB" >> "$1"

# This example catches duplicate Signed-off-by lines.

#test "" = "$(grep '^Signed-off-by: ' "$1" |
#	 sort | uniq -c | sed -e '/^[ 	]*1[ 	]/d')" || {
#	echo >&2 Duplicate Signed-off-by lines.
#	exit 1
#}

# The commit message file is passed as the first argument
commit_msg_file=$1
commit_msg=$(cat "$commit_msg_file")

# Define the valid commit message format
#commit_regex="^(feat|fix|docs|style|refactor|revert|ench)\(\w+\): .+ JIRA-[0-9]+$"
commit_regex="^(feat|fix|docs|style|refactor|revert|enh)(\(\w+\))?: .+ JIRA-[0-9]+$"


# Check if the commit message matches the required format
if [[ ! "$commit_msg" =~ $commit_regex ]]; then
    echo "ERROR: Commit message does not follow the required format!"
    echo "Format should be: <type>(<scope>): <subject> JIRA-[0-9]"
    echo "==================="
    echo "Allowed <type> values: feat, fix, docs, style, refactor, revert, enh"
    echo "Description of type:"
    echo "==================="
    echo "feat: A new feature"
    echo "fix: A bug fix"
    echo "docs: Documentation only changes"
    echo "style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)"
    echo "refactor: A code change that neither fixes a bug nor adds a feature"
    echo "revert: Reverts a previous commit"
    echo "enh: An enhancement to the project"
    echo "==================="
    exit 1
fi
```