<h1> Mission 1 - Configuration DNS & Web</h1>

<h2> DNS </h2>
<h3> Introduction </h3>
<hr>
Le service TCP/IP DNS (Domain Name Service) permet d'accéder à un site par son nom de domaine qualifié et non par adresse IP. Nos sites seront donc accessible avec leurs noms comme par exemple www.wt14.ephec-ti.be et non par leur adresse IP.
 
<h3>Installation</h3>
<hr>
Nous avons décider de travailler avec BIND. Une image docker du dockerHub était proposé par le professeur, nous avons donc choisi de travailler avec celle-ci.<br><br>

> sameersbn/bind/

Il nous faut donc construire l'image de Bind qui est disponible sur le dockerHub

> sudo docker pull sameersbn/bind 

Pour lancer le container on utilisera la commande run ainsi que certaines options.
Bind a besoin de l'ouverture des ports 53tcp et udp ainsi que le port 10000 le son fonctionnement. (le port 10000 pour la configuration de webmin) nous faisons un volume (-v) afin d'avoir un accès dans notre directory sans devoir entrer dans l'image pour modifier les fichiers de config.<br>
> docker run --name bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp -v /home/nomUser/bind/:/data sameersbn/bind:latest

Nous pouvons quand même entrer dans le container docker avec la commande suivante.<br>
> sudo docker exec -ti bind bash

<h3> Configuration </h3>
<hr>
Pour ne pas utiliser des outils "facile" entre autres la vue graphique de webmin nous avons décider de configurer BIND en ligne de commande. 3 fichiers principaux sont a modifier. (les chemin indiquer sont les chemin à l'intérieur du container)<br><br>

* etc/bind/named.conf.local <br>
* etc/bind/named.conf.options <br>
* etc/bind/zones/db.wt14.ephec-ti.be (a créer) <br>

**1. named.conf.local -> On ajoute une zone master pour faire de BIND9 notre serveur maître.**
 > zone "wt14.ephec-ti.be"{ <br>
>   type master; <br>
>   file "/etc/bind/zones/db.wt14.ephec-ti.be"; <br>
>  };

**2. named.conf.options -> On ajoute l'adresse DNS de google pour avoir un forwarder pour l'accès à internet. On ajoute également l'option listen-on ce qui permet de définir l'adresse ip qui sera utilisé en tant que DNS interne à l'entreprise.<br>**
> options {<br>
>         directory "/var/cache/bind";<br>
> <br>
>         forwarders {<br>
>                 8.8.4.4;<br>
>          };<br>
> <br>
>         dnssec-validation auto;<br>
> <br>
>         auth-nxdomain no;    # conform to RFC103<br>
>         listen-on {any;};<br>
>         listen-on-v6 { any; };<br>
> };

**3. En dernier lieu on crée le fichier db.wt"n° du groupe".ephec-ti.be**<br><br>
> ;<br>
> ;BIND File<br>
> ;<br>
> <br>
> $TTL 1d<br>
> $ORIGIN wt14.ephec-ti.be.<br>
> @       1D      IN      SOA     ns1.wt14.ephec-ti.be. root.wt14.ephec-ti.be. (<br>
>                                 1       ; serial<br>
>                                 3H      ; refresh<br>
>                                 15      ; retry<br>
>                                 1w      ; expire<br>
>                                 3h)     ;<br>
> <br>
> ;NS RECORDS<br>
>         IN      NS      ns1.wt14.ephec-ti.be.           ;Utilisé pour définir quels serveurs répondent pour cette zone. <br>
> <br>
> <br>
> ;A Records <br>
> ns1     IN      A       54.37.65.61                     ; Cet enregistrement fait correspondre une adresse IP à un nom de machine. <br>
> <br>
> <br>
> ;Configuration WEB <br>
> <br>
> web             IN      A       54.37.65.61 ; VPS - JULIEN <br>
> <br>
> www             IN      CNAME   web <br>
> b2b             IN      CNAME   web <br>
> intranet        IN      CNAME   web <br>

<h3> Finalité </h3><hr>
Pour que tout ces paramètres soient pris en compte il ne faut pas oublier de reload BIND.<br>
> /etc/init.d/bind9 reload
<h2> Web </h2>

Pour le Web nous avons utilisé NGINX<br>
Le serveur NGINX devra gérer 3 site :<br>

* un site qui présentera l'entreprise <br>
* un site qui permettra aux revendeurs de commander <br>
* un site intranet accessible aux employés <br>

<h3> Installation du serveur Web </h3>

Nous avons donc décidé de travailler avec **NGINX**
Nous lançons l'image docker avec la commande ci-dessous <br>
`docker run --name nginx -p 80:80 -p 443:443  -v /home/nomUser/siteWeb:/usr/share/nginx/html:rw -d nginx`

Après avoir crée vos pages html dans vos sous dossier /www /b2b et /intranet (puisque nous avons indiquer ces trois sites dans le DNS) il nous faut configurer la configuration de NGINX. Rendez dans vous dans le docker NGINX grâce ç la comande
`sudo docker exec -ti nginx bash`

allé dans la config et ouvrer la dans vim
`vim /etc/nginx/conf.d/default.conf`

Ensuite remplacer l'ancienne config par celle ci dessous

> server {
>         listen 80;
>
>         root /usr/share/nginx/html/www;
>         index index.html index.htm;
>
>         server_name www.wt14.ephec-ti.be;
>
>         location / {
>                 try_files $uri $uri/ =404;
>         }
>
> } 


à adapter par rapport aux serveur (l'exemple ici est pour le www).