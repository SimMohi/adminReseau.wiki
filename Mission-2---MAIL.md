<h2> Mail </h2>

<h3> Chargement des ressources </h3>

Nous allons utiliser l'image suivante 
> docker pull tvial/docker-mailserver:latest

Nous allons charger les outils utiles au serveur mail

<pre>
<code>
 curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh
 curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
 curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist
</code>
</pre>

Rem : Si vous n'êtes pas en su n'oubliez pas de mettre sudo devant chaque commande.

Modifier le dossier .env et le docker-compose suivant votre config.

<h3> Mise en opération du mail de base</h3>

Crée un compte

> ./setup.sh email add utilisateur@mondomain.ex [motdepasse]

On genère la clé DKIM pour le mail

> ./setup.sh config dkim

Votre clé se trouve dans le fichier `config/opendkim/keys/domain.tld/mail.txt` vous devrez indiquer dans votre fichier de zone cette clé comme configuré dans mon fichier DNS (allé voir dans le code)

Nous pouvons enfin lancer le container

> docker-compose up -d mail

Le mail de "base" est mis en place.

<h3> PostfixAdmin & co </h3>
Etat de la mise en place <br>

![img](https://www.forumfr.com/applications/core/interface/imageproxy/imageproxy.php?img=http://img15.hostingpics.net/pics/851914cagoculte.jpg&key=b28ae043934b3541cbcd681ea0f7d0905e43e3f11d52a2b9813c6fff35325282)