# Contact with CI team to create your Gerrit & Jenkins account
Verify your account by gerrit link
http://101.132.142.37:14586/#/q/status:open

## Setup your public key
	$ssh-keygen
	This will generate your private&public key under ~/.ssh/id_rsa  ~/.ssh/id_rsa.pub (linux and macOS)
	$cat ~/.ssh/id_rsa.pub
	from gerrit account "Settings---->SSH Public Keys" to add your public key content

## Clone nuttx and apps source code
	1. find nuttx project from Gerrit menu  "Projects---->List ----> nuttx" and enter
	2. click "Clone with commit-msg hook" button, and copy the showing message and excute the clone command in terminal
	$git clone ssh://**_zhiqiang_**@101.132.142.37:30149/nuttx && scp -p -P 30149  \
	zhiqiang@101.132.142.37:hooks/commit-msg nuttx/.git/hooks/