# #1.
### git 설정 시 error
<br>
error message<br>
`To https://github.com/sejinq/MujiBot.git`
 `! [rejected]        master -> master (non-fast-forward)`
`error: failed to push some refs to 'https://github.com/sejinq/MujiBot.git'`
`hint: Updates were rejected because the tip of your current branch is behind`
`hint: its remote counterpart. Integrate the remote changes (e.g.`
`hint: 'git pull ...') before pushing again.`
<br>
git pull/ git pull --rebase 후에도 push error가 해결되지 않았다.
<br>
초기 설정이라(문제가 없을거라고 판단)
$ git push -f origin master
강제 push를 사용하여 해결.
