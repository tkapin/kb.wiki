# Git

## Generic commands

Git log (one liner)

    git log --graph --all --decorate --oneline

Git create global alias

    git config --global alias.ll 'log --graph --all --decorate --oneline'

Content of .profile

    function tc() { start /C/totalcmd/TOTALCMD64.EXE //O //L "$(pwd -W)" //P=L; }

    cd /c/_main/git

Create branch

    git branch <branch-name>
    git branch --list
    git checkout <branch-name>

Create and checkout branch

    git checkout -b <branch-name>

Push branch with upstream

    git push --set-upstream origin <branch-name>

## Setting up a new forked repo (e.g., from dotnet)

    gh repo clone <repo>
    # set upstream to no-push
    git remote set-url --push upstream no_push
    # rename origin and upstream
    git remote rename upstream dotnet
    git remote rename origin tkapin
