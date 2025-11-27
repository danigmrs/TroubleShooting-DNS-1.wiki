# Troubleshooting Situation 1 – Problème de résolution DNS 
● **Auteur** : Daniel Guimaraes <br>
● **Date** : 26/11/2025
## 🔎 1. Symptôme observé
Les clients du réseau peuvent atteindre Internet via une IP :

```bash
ping 8.8.8.8 → OK
```

Mais la résolution de noms échoue :

```bash
ping www.google.com → Temporary failure in name resolution
```

➡️ La connectivité IP fonctionne.  
➡️ Le problème vient clairement du **DNS**.

---

## 📡 2. Analyse Wireshark
Sur un client, lancement de Wireshark avec le filtre :

```
dns
```

Lors du `ping www.google.com`, on observe :

- Requête DNS envoyée à `192.168.0.2` (serveur resolver)
- Réponse du resolver :

```
Standard query response: Refused
```

➡️ Le serveur DNS **refuse** de traiter la requête.  
➡️ Le client ne reçoit donc aucun enregistrement A ou AAAA.
<img width="1712" height="674" alt="Capture d’écran 2025-11-26 200345" src="https://github.com/user-attachments/assets/8531dd76-231f-4b39-a79c-38b2669a0021" />
---

## 🛠 3. Analyse de la configuration BIND
Sur le serveur resolver, ouverture du fichier :

```
/etc/bind/named.conf
```

### ❌ 3.1. Mauvais réseau dans `allow-recursion`
Configuration trouvée :

```conf
allow-recursion {
    192.168.1.0/24;
    127.0.0.1/32;
};
```

Or les clients sont sur le réseau :

```
192.168.0.0/24
```

➡️ Les clients **ne sont pas autorisés** à utiliser la récursion DNS.  
➡️ BIND renvoie donc **"Refused"**.



---

### ❌ 3.2. Aucun forwarder configuré
Aucun forwarder n’est défini dans la section `options`.  
Dans un labo, le resolver n’a pas accès direct aux serveurs racine → la résolution externe échoue.
<img width="1378" height="792" alt="Capture d’écran 2025-11-26 200505" src="https://github.com/user-attachments/assets/cf6e23bb-17e3-4fac-b69c-523c7cbb0f7a" />

---

## 🟩 4. Corrections apportées

### ✔ Correction 1 : Autoriser le bon réseau
```conf
allow-recursion {
    192.168.0.0/24;
    127.0.0.1/32;
};
```

### ✔ Correction 2 : Ajouter des forwarders + `forward only`
```conf
forwarders {
    1.1.1.1;
    8.8.8.8;
};

forward only;
```
<img width="1840" height="974" alt="Capture d’écran 2025-11-27 152400" src="https://github.com/user-attachments/assets/dce768f4-0def-47be-a2e1-d2ec587a9b89" />

→ BIND utilise uniquement les DNS publics pour la résolution externe.
![alt](url)
---

## 🧪 6. Vérification

```bash
ping www.google.com    → OK
ping www.woodytoys.lab → OK
```

Dans Wireshark :  
- Réponse A valide  
- Plus de "Refused" → "No ERROR"
<img width="1455" height="681" alt="Capture d’écran 2025-11-26 201006" src="https://github.com/user-attachments/assets/28588361-5a78-466e-b2b8-6377dbb1845e" />

---

## ✅ 7. Conclusion
Le problème venait de deux erreurs de configuration :

1. `allow-recursion` utilisait le mauvais réseau (`192.168.1.0/24`)
2. Aucun `forwarder` + absence de `forward only`

Après correction et redémarrage, la résolution DNS fonctionne.
