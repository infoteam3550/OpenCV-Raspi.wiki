# Installer Eclipse

Installer Eclipse dans un Raspberry Pi est simple. Par contre, il y a certaines limitations. Par exemple, la version d'Eclipse venant avec Raspbian **ne supporte pas Git**. Il est tout de même utile d'avoir un IDE. Pour installer Eclipse, il suffit d'ouvrir un terminal et d'écrire:

`sudo apt-get update`
`sudo apt-get upgrade`
`sudo apt-get install eclipse`

# Installer OpenCV

Installer OpenCV 3 est plus compliqué. Afin d'installer OpenCV 3, il faut tout d'abord installer certains programmes via le Terminal, et de préférence mettre à jour le Raspberry Pi:

`sudo apt-get update && sudo apt-get upgrade`

Avant de mettre à jour le firmware du Raspberry Pi, il faut être **ABSOLUMENT** certain que le Raspberry Pi ne s'éteindra pas, au risque de le bricker. Une fois certain, on peut faire:

`sudo rpi-update`

Ensuite, on peut commencer à installer les dépendances:

`sudo apt-get install build-essential git cmake cmake-curses-guisudo pkg-config libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libgtk2.0-dev libatlas-base-dev gfortran python2.7-dev python3-dev git`

Dépendament de la vitesse d'Internet, ceci peut prendre un certain temps. Il faudra ensuite télécharger le code source d'OpenCV:

`cd ~`    
`git clone https://github.com/Itseez/opencv/`    
`cd opencv`  

Il faudra maintenant configurer la compilation:

`ccmake ./`

Ceci vous fera entrer dans l'interface de CMake

![CMake Blank](http://i.imgur.com/S47jIZc.png)

Il faudra générer les options de configuration en faisant `c`, ce qui donnera un écran ressemblant à cela:

