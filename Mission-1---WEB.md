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
<pre>
<code>
server {
         listen 80;

         root /usr/share/nginx/html/www;
         index index.html index.htm;

         server_name www.wt14.ephec-ti.be;

         location / {
                 try_files $uri $uri/ =404;
         }

 } 
</code>
</pre>

à adapter par rapport aux serveur (l'exemple ici est pour le www).