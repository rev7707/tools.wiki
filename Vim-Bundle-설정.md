1. vim 및 utility(ctags, cscope) 설치
    $ sudo apt-get install ctags cscope vim

2. vim 환경설정 (vundle을 이용해 plugin 들을 설치하기 위한 사전작업)
    $ mkdir -p ~/.vim/bundle
    $ cd ./vim/bundle
    $ git clone https://github.com/gmarik/vundle.git ~/.vim/bundle/vundle
    $ vi ~/.vimrc     (환경설정파일 생성)

https://github.com/gmarik/vundle 를 참고해 아래와 같이 설정파일을 추가합니다.
저의 경우 초기 설치할 Plugin으로 아래를 선택하였습니다.

    Bundle 'The-NERD-tree'
    Bundle 'The-NERD-Commenter'
    Bundle 'taglist.vim'
    Bundle 'cscope.vim'

수정을 마친 후, vim을 재 실행한 후, ":BundleInstall" 을 통해 Plugin을 설치합니다.

