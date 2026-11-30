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