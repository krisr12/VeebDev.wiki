Domeen: https://www.namecheap.com/

Server: https://www.digitalocean.com/

Kasutasin DigitalOceani poolt pakutavat "one-click apps" võimalust installimiseks WordPress 4.9.1 Ubuntu 16.04 distributsioonile.
Seejärel kasutasin GitHubi Student Developer Packist NameCheapi poolt pakutavat tasuta domeeni ja sidusin selle serveri IP-ga.

Turvalise ühenduse loomiseks kasutasin esialgu [seda artikklit.](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04)

Probleem tekkis Let's Encrypt setrifikaadi registreerimisega:

![lets encrypt ei lase uusi ühendusi luua](https://i.imgur.com/3ys5Vzy.png)

Mind aitas [see artikkel](https://community.letsencrypt.org/t/solution-client-with-the-currently-selected-authenticator-does-not-support-any-combination-of-challenges-that-will-satisfy-the-ca/49983).

Lisaks kasutasin veel õpetusi [siit lehelt](http://www.wpbeginner.com/wp-tutorials/9-most-useful-htaccess-tricks-for-wordpress/), et turvalisust veelgi tõsta.


