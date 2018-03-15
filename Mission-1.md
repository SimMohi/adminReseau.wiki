<h1> Mission 1 - Configuration DNS & Web</h1>

<h2> DNS </h2>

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
