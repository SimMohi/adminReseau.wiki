<h2> Partage de fichiers </h2>

Nous avons choisi d'utiliser un système WebDAV type OwnCloud. <br>
Lancez la commande run suivante :

>docker run -p 80:80 -p 443:443 -d -v/home/dam/owncloud/data:/var/www/html owncloud

Il faut ensuite se rendre à l'adresse <a>http://54.37.65.53/index.php/login</a>, créez vous ensuite un compte admin et connectez vous, vous pouvez à présent créer les utilisateurs et leurs groupes.


