git --version
git config --global user.name "Иван Петров"
git config --global user.email "ivan.petrov@example.com"
git config --global init.defaultBranch main
git config --global --list
ssh-keygen -t ed25519 -C "ivan.petrov@example.com"
cat ~/.ssh/id_ed25519.pub # открытый ключ: его копируем на GitHub
ssh -T git@github.com # проверка подключения
git remote add origin https://github.com/LeouMel/timp-git-public.git
git push -u origin main