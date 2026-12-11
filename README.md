<!-- Modèle d'une entrée du journal de veille : copiez ce bloc en haut de README.
md à chaque veille. -->
# Mon journal de veille 

## 30/10/2026 -- Les mots de passe

- **Source** : [Mots de passe : recommandations pour maîtriser sa sécurité](https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite)
- CNIL
**Ce que j'ai appris** : <!-- 2/3 phrases, avec vos mots. -->
**Pourquoi c'est utile pour un développeur web** : <!-- une phrase.-->
**Ce que je veais faire ou vérifier** : <!-- une action conrète (réglage, habitude, lecture). -->

## 13/11/2026 -- CSS Baseline 

- **Source** : [CSS baseline : Baseline compatibility](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility)
-- MDN
**Ce que j'ai appris** : En résumé, Baseline vous indique les différentes fonctionnalités prises en charge par les différents navigateurs. Cependant, il ne vous permet pas de savoir si ces fonctionnalités sont compatibles avec :
==> Les appareils plus anciens et les anciennes versions des navigateurs.

==> Les navigateurs qui ne sont pas couverts par la définition de Baseline, tels que les navigateurs intégrés aux systèmes d’exploitation (WebViews).

==> Les technologies d’assistance, comme les lecteurs d’écran.

Chaque fonctionnalité est associée à un niveau de disponibilité :

Largement disponible (Widely Available) : ces fonctionnalités bénéficient d’un historique de prise en charge cohérent dans chacun des navigateurs Baseline depuis au moins 2,5 ans.

Nouvellement disponible (Newly Available) : ces fonctionnalités fonctionnent dans au moins la dernière version stable de chacun des navigateurs Baseline, mais peuvent ne pas être compatibles avec les anciens navigateurs et appareils.

**Pourquoi c'est utile pour un développeur web** : Baseline identifie la disponibilité des fonctionnalités de la plateforme Web dans les principaux navigateurs, notamment les API, les propriétés CSS et la syntaxe JavaScript.

**Ce que je veais faire ou vérifier** : continuer a me renseigner sur la baseline accessibilty 

## 20/11/2026 -- Specifying JavaScript

- **Source** : [Specifying JavaScript ==> Await Dictionary](https://tc39.es/)
-- MDN
**Ce que j'ai appris** : le TC39 est le comité technique d’Ecma International qui fait évoluer ECMAScript ; une proposition passe par des étapes (stages) de 0 à 4 ; au stage 4, elle est terminée et entre dans la norme de l’année. toSorted vient de Change Array by Copy, année de publication prévue 2023 (liste vérifiée le 10/11/2026), avec toReversed, toSpliced et with.

## 30/11/2026 -- Cross Site Scripting Prevention Cheat Sheet

- **Source** : [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- CNIL
**Ce que j'ai appris** :  une injection, c’est une donnée envoyée par l’utilisateur qui est interprétée comme une commande (SQL, système, HTML ou JavaScript) ; le XSS en est une forme, dans le navigateur.
**Pourquoi c'est utile pour un développeur web** : <!-- une phrase.-->
**Ce que je veais faire ou vérifier** : Utilisez toujours des guillemets doubles (") ou simples (') pour les attributs HTML. N’insérez pas de code, d’identifiants ou d’expressions non fiables. Si vous utilisez JSON (JavaScript Object Notation), vérifiez que l’en-tête Content-Type est bien défini sur application/json et non sur text/html afin de prévenir les attaques XSS.

## 04/12/2026 -- HTML5 Security Cheat Sheet

- **Source** : [HTML5 Security Cheat Sheet Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#html5-security-cheat-sheet)
- CNIL
**Ce que j'ai appris** :  Messagerie Web (également appelée messagerie inter-domaines ou Cross-Domain Messaging)
La messagerie Web permet d'échanger des messages entre des documents provenant de domaines différents, par exemple entre un document HTML et un fichier JavaScript.
ne pas y ranger d’informations sensibles ni d’identifiant de session (Do not store session identifiers in local storage) ; une seule faille XSS permet de lire tout son contenu, et aussi d’y écrire : ne pas considérer ce qu’on y relit comme fiable (à rappeler en semaine 10, quand les favoris seront relus depuis le navigateur) ; préférer sessionStorage si la persistance n’est pas nécessaire.

Important :

Une simple faille dans votre code peut permettre à un attaquant d'accéder facilement à votre page. Il est donc essentiel de toujours vérifier et sécuriser votre code avant sa mise en production.

**Pourquoi c'est utile pour un développeur web** : Les navigateurs actuels autorisent l'utilisation d'URL provenant de domaines différents. Ce comportement peut entraîner des risques d'injection de code par un attaquant distant.
Soyez particulièrement vigilant lors de l'utilisation d'URL absolues.

**Ce que je veais faire ou vérifier** : Partage des ressources entre origines (CORS – Cross-Origin Resource Sharing)
Valider les URL transmises à la méthode XMLHttpRequest.open.

Recommandations :

Toujours vérifier l'attribut origin afin de s'assurer que le message ne provient pas d'une source inconnue.
Utiliser postMessage avec une origine spécifique plutôt que "*" afin de sécuriser la communication et d'éviter l'envoi de données à un destinataire non autorisé.
Vérifier que l'origine correspond bien au nom de domaine pleinement qualifié (FQDN – Fully Qualified Domain Name).
Utiliser la méthode textContent pour attribuer une valeur à un élément HTML.

## 11/12/2026 -- les avis de sécurité du CERT-FR.

- **Source** : [Multiples vulnérabilités dans Microsoft Edge](https://cert.cyber.gouv.fr/avis/CERTFR-2026-AVI-1697/)
- CERT-FR
**Ce que j'ai appris** :
date de premier et denèire version publier ==> 9 décembre 2026
==> les sytèmes affectés : Microsoft Edge versions antérieures à 156.0.4314.127 et Microsoft Edge versions antérieures à 158.0.4370.61
**Pourquoi c'est utile pour un développeur web** : lires et verfiéfier pour être au courant des nouvelles vunrabilités; Se référer au bulletin de sécurité de l'éditeur pour l'obtention des correctifs (si'il y en un)
