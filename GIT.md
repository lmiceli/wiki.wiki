https://www.youtube.com/watch?v=t4c2Dde9yi0

# windows config 

C:\Program Files\Git\etc\profile.d

# autocompletion 

curl -O https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash
mv git-completion.bash .git-completion.bash

## delete branch locally and remote
http://stackoverflow.com/a/227026

git branch --merged

git push origin --delete <branch_name>

git branch -d <branch_name>


## configurar .gitconfig y encontrar el archivo en windows (luego usar los alias que tengo en gist)

git config --list --show-origin

## rebase from origin

git pull --rebase origin master (or development)


## git hooks (nocommit)

as per 
http://jakemccrary.com/blog/2015/05/31/use-git-pre-commit-hooks-to-stop-unwanted-commits/
(solo el codigo)

and


https://tygertec.com/git-hooks-practical-uses-windows/

## el segundo es importante O NO FUNCIONA EN WINDOWS

### had to create it and changed first line and use the newr hook configuration

git config --global core.hooksPath '~/.githooks'

this file in: C:\Users\leonardo.miceli\.git-templates\pre-commit (no extension NO LO USES)


or 


## C:\Users\leonardo.miceli\\.githooks\pre-commit (ESTE SI)

	#!C:/Program\ Files/Git/usr/bin/sh.exe

	if git rev-parse --verify HEAD >/dev/null 2>&1
	then
		against=HEAD
	else
		# Initial commit: diff against an empty tree object
		against=$(git hash-object -t tree /dev/null)
	fi

	patch_filename=$(mktemp -t commit_hook_changes.XXXXXX)
	git diff --exit-code --binary --ignore-submodules --no-color > $patch_filename
	has_unstaged_changes=$?

	if [ $has_unstaged_changes -ne 0 ]; then
		echo "Stashing unstaged changes in $patch_filename."
		git checkout -- .
	fi

	quit() {
		if [ $has_unstaged_changes -ne 0 ]; then
			git apply $patch_filename
			if [ $? -ne 0 ]; then
				git checkout -- .
				git apply $patch_filename
			fi
		fi

		exit $1
	}


	# Redirect output to stderr.
	exec 1>&2

	files_with_nocommit=$(git diff --cached --name-only --diff-filter=ACM $against | xargs grep -i "nocommit" -l | tr '\n' ' ')

	if [ "x${files_with_nocommit}x" != "xx" ]; then
		tput setaf 1
		echo "File being committed with 'nocommit' in it:"
		echo $files_with_nocommit | tr ' ' '\n'
		tput sgr0
		quit 1
	fi

	quit 0



