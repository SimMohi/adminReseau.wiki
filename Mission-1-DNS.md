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
<pre>
<code>
 zone "wt14.ephec-ti.be"{ <br>
   type master; <br>
   file "/etc/bind/zones/db.wt14.ephec-ti.be"; <br>
  };
</code>
</pre>

**2. named.conf.options -> On ajoute l'adresse DNS de google pour avoir un forwarder pour l'accès à internet. On ajoute également l'option listen-on ce qui permet de définir l'adresse ip qui sera utilisé en tant que DNS interne à l'entreprise.<br>**
<pre>
<code>
 options {
         directory "/var/cache/bind";
 
         acl goodclients {
                localhost;
                localnets;
                54.37.65.53;  //VPS de Simon
                54.37.65.54;  //VPS de Humbert
                54.37.65.61;  //VPS de Julien
        };
        recursion yes;
        allow-query { goodclients; };
 
         dnssec-validation auto;
 
         auth-nxdomain no;    # conform to RFC103
         listen-on {any;};
         listen-on-v6 { any; };
 };
</code>
</pre>
**3. En dernier lieu on crée le fichier db.wt"n° du groupe".ephec-ti.be**<br><br>
<pre>
<code>
;
;BIND File
;

$TTL 1d
$ORIGIN wt14.ephec-ti.be.
@       1D      IN      SOA     ns1.wt14.ephec-ti.be. root.wt14.ephec-ti.be. (
                                 1       ; serial
                                 3H      ; refresh
                                 15      ; retry
                                 1w      ; expire
                                 3h)     ;
 
 ;NS RECORDS
         IN      NS      ns1.wt14.ephec-ti.be.           ;Utilisé pour définir quels serveurs répondent pour cette zone. 
 
 
 ;A Records 
 ns1     IN      A       54.37.65.61                     ; Cet enregistrement fait correspondre une adresse IP à un nom de machine. 
 
 
 ;Configuration WEB 
 
 web             IN      A       54.37.65.61 ; VPS - JULIEN 
 
 www             IN      CNAME   web <br>
 b2b             IN      CNAME   web <br>
 intranet        IN      CNAME   web <br>
</code>
</pre>
<h3> Finalité </h3><hr>
Pour que tout ces paramètres soient pris en compte il ne faut pas oublier de reload BIND.<br>
> /etc/init.d/bind9 reload