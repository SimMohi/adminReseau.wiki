<h2> VOIP </h2>

Nous allons utiliser l'image suivante

> docker pull matiuso/debisterisk

Ensuite lancer l'image

> docker run -dti --name=voip2 -p 5060:5060 -p 5060:5060/udp matiuso/debisterisk

Dans le docker nous allons configurer 4 fichiers qui sont : 

* users.conf
* extensions.conf
* sip.conf
* iax.conf

<hr>

**users.conf**
<pre>
<code>
[commun](!)             ; Nom du template (ici commun) <br>
type=friend             ; Type d'objet SIP (friend = utilisateur) <br>
host=dynamic            ; On peut se connecter à ce compte SIP à partir de n'importe quelle adresse IP <br>
dtmfmode=rfc2833        ; Mode du DTMF Lien https://fr.wikipedia.org/wiki/Code_DTMF <br>
disallow=all            ; Désactiver tous les codecs <br>
allow=ulaw              ;Activer les codecs ulaw <br>
contect=work            ;Contexte (exploité par le fichier extensions.conf) <br>

; Nouveau user
[6001](commun)          ; Numéro sip et template utilisé <br>
fullname = Walter White ; Nom complet de l'utilisateur (ce qui s'affichera sur le téléphone) <br>
username = wwhite       ; Nom de l'utilisateur <br>
secret=secret           ; Mot de passe <br>
</code>
</pre>