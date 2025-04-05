# File Level

## Revert a file to the previous check-in

```sh
git checkout -- filename
```

## Amend and push

```sh
git commit --amend
git push --force-with-lease
```

## Use different ssh

Add a file `.ssh/config`

```sh
Host <ssh_ref_name>
  HostName github.com
  Port 22
  User <handle>
  IdentityFile ~/.ssh/<ssh_private_key_file>
```

Set remote origin

```sh
git remote set-url origin git@<ssh_ref_name>:<repo_user_account>/<repo_name>.git
```