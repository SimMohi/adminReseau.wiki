<h2> Partage de fichiers </h2>

Nous avons choisi d'utiliser un système WebDAV type OwnCloud. <br>
Lancez la commande run suivante :

>docker run -p 80:80 -p 443:443 -d -v/home/dam/owncloud/data:/var/www/html owncloud

Il faut ensuite se rendre à l'adresse <a>http://54.37.65.53/index.php/login</a>, créez vous ensuite un compte admin et connectez vous, vous pouvez à présent créer les utilisateurs et leurs groupes.

<h2>Accès aux fichiers partagés via l’explorateur natif du système (Windows)</h2>

Dans un premier temps, il faut modifier le registre windows, pour cela tapez "regedit.exe" via "Exécuter".<br>
et suivez le chemin : 

>HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\

Ensuite, modifier la valeur de "BasicAuthLevel" de 1 vers 2: 
![](http://puu.sh/AuwcX/e6cba165c3.png)

Il faut ensuite redémarrer le service Webclient => Services => Webclient => redémarrer <br>

![](http://puu.sh/Auwm8/87636ba98b.png)

Pour se connecter, rendez vous dans "Ce Pc" => connectez un lecteur réseau => \\\54.37.65.53\remote.php\webdav
![](http://puu.sh/AuwBI/3ed79e8c21.jpg)






