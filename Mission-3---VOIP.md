<h2> VOIP </h2>

Nous allons utiliser l'image suivante

> docker pull matiuso/debisterisk

Ensuite lancer l'image

> docker run -dti --name=voip2 -p 5060:5060 -p 5060:5060/udp matiuso/debisterisk

Dans le docker nous allons configurer 5 fichiers qui sont : 

* users.conf
* extensions.conf
* voicemail.conf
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

<hr>
**extensions.conf**
servira à diriger les appels.<br>
exemple de configuration 
<pre>
<code>
[general]
static=yes
writeprotect=no
clearglobalvars=no
[globals]
CONSOLE=Console/dsp             ; Console interface for demo
IAXINFO=guest                   ; IAXtel username/password
TRUNK=DAHDI/G2                  ; Trunk interface
TRUNKMSD=1                  ; MSD digits to strip (usually 1 or 0)

[work]
exten => _6XXX,1,Dial(SIP/${EXTEN},20)
exten => _6XXX,2,VoiceMail(${EXTEN}@work)

;Numéro de la boite vocale
exten => 600,1,VoiceMailMain(${CALLERID(num)}@work)
</code>
</pre>

<hr>

**voicemail.conf**
Voicemail servira à la configuration des boites vocales <br>
Exemple de configuration de voicemail
<pre>
<code>
[general]
format=wav49|gsm|wav
;serveremail=maison-voicemail@test.com
;attach=yes
maxsilence=10
silencethreshold=128
maxlogins=3
sendvoicemail=yes

[work]
6001 => 1234,John DOE
6002 => 1234,Albert DUPONT
</code>
</pre>

<hr>
<h2> Fonctionnalité dial plan </h2>
<table>
	<thead>
		<tr>
			<th>Service</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Direction</td>
			<td>Un numéro qui peut joindre l'intérieur et l'extérieur. Ne peut peut être appeler directement. Les appels sont retransmis à le secrétaire, qui lui peut appeler la direction.</td>
		</tr>
		<tr>
			<td>Secretaire</td>
			<td>Il dispose d’un PC sur lequel se trouve un soft-phone, lui permettant de contacter n’importe quel service.</td>
		</tr>
		<tr>
			<td>Service Comptable</td>
			<td>Réparti dans deux bureaux, il dispose d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception de la direction.</td>
		</tr>
		<tr>
			<td>Commerciaux</td>
			<td>Réunis dans un même bureau, ils peuvent joindre l’extérieur et tout le monde en interne à l’exception de la direction. Ils disposent également de smartphones avec lesquels ils peuvent téléphoner en déplacement.</td>
		</tr>
		<tr>
			<td>Ouvriers</td>
			<td>Ils disposent d’un poste de téléphonie IP dans leur atelier pour joindre les autres départements internes.</td>
		</tr>
	</tbody>
</table>

<hr>
<h2> Dial Plan </h2>

<table><div>DialPlan du groupe 14</div>
	<thead>
		<tr>
			<th>Service</th>
			<th>Nom Employé</th>
			<th>N°</th>
			<th>VoiceMail</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>Direction</th>
			<td>Daenerys Targaryen</td>
			<td>5001</td>
			<td>5001</td>
		</tr>
		<tr>
			<th>Secrétaire</th>
			<td>Gregor Clegane</td>
			<td>5002</td>
			<td>5002</td>
		</tr>
		<tr>
			<th>Comptables</th>
			<td></td>
			<td>6000</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td>Tyrion Lannister</td>
			<td>6001</td>
			<td>6000</td>
		</tr>
		<tr>
			<td></td>
			<td>Cersei Lannister</td>
			<td>6002</td>
			<td>6000</td>
		</tr>
		<tr>
			<th>Commerciaux</th>
			<td></td>
			<td>70XX</td>
			<td></td>
		</tr>
		<tr>
			<td>Commercial</td>
			<td>Arya Stark</td>
			<td>7001</td>
			<td>7001</td>
		</tr>
		<tr>
			<td>Commercial</td>
			<td>Jon Snow</td>
			<td>7002</td>
			<td>7002</td>
		</tr>
		<tr>
			<th>Atelier</th>
			<td>Julien</td>
			<td>8001</td>
			<td>8001</td>
		</tr>
		<tr>
			<th>Atelier</th>
			<td>Humbert</td>
			<td>8002</td>
			<td>8002</td>
		</tr>
                <tr>
			<th>Atelier</th>
			<td>Simon</td>
			<td>8003</td>
			<td>8003</td>
		</tr>
                <tr>
			<th>Atelier</th>
			<td>Shantou</td>
			<td>8004</td>
			<td>8004</td>
		</tr>
	</tbody>
</table>
<table><div>DialPlan du groupe 2</div>
	<thead>
		<tr>
			<th>Service</th>
			<th>Nom Employé</th>
			<th>N°</th>
			<th>VoiceMail</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>Direction</th>
			<td>Directeur</td>
			<td>1001</td>
			<td>1001</td>
		</tr>
		<tr>
			<th>Secrétaire</th>
			<td>Secrétaire</td>
			<td>1002</td>
			<td>1002</td>
		</tr>
		<tr>
			<th>Bureau Comptable</th>
			<td></td>
			<td>2000</td>
			<td></td>
		</tr>
		<tr>
			<td></td>
			<td>Comptable1</td>
			<td>2001</td>
			<td>2000</td>
		</tr>
		<tr>
			<td></td>
			<td>Comptable2</td>
			<td>2002</td>
			<td>2000</td>
		</tr>
		<tr>
			<th>Commerciaux</th>
			<td></td>
			<td>30XX</td>
			<td></td>
		</tr>
		<tr>
			<td>Commercial1</td>
			<td>Commercial1</td>
			<td>3001</td>
			<td>3001</td>
		</tr>
		<tr>
			<td>Commercial2</td>
			<td>Commercial2</td>
			<td>3002</td>
			<td>3002</td>
		</tr>
		<tr>
			<th>Atelier</th>
			<td>Louis</td>
			<td>4001</td>
			<td>4001</td>
		</tr>
		<tr>
			<th>Atelier</th>
			<td>Justine</td>
			<td>4002</td>
			<td>4002</td>
		</tr>
                <tr>
			<th>Atelier</th>
			<td>Justin</td>
			<td>4003</td>
			<td>4003</td>
		</tr>
	</tbody>
</table>