---
title: "Les outils et services que j'utilise au quotidien"
---

Je fais cette page pour rediriger facilement les personnes qui me posent des questions sur les outils que j'utilise, mais ce n'est pas moi qui vous incitera à consommer plus !

## Matériel

- Ordinateur portable : Apple [MacBook Pro 14" 2023](https://support.apple.com/en-us/111340) (M2 Max), une machine incroyable
- J'ai monté mon ordinateur de bureau en 2012, que je fais progressivement évoluer depuis
- Écran : LG 34WN780-B
- Téléphone : Google Pixel 8a
- Liseuse: [BOOX Go 10.3](https://euroshop.boox.com/products/boox-go-10-3) sous Android pour utiliser Zotero
- Souris et clavier : Logitech MX Keys & MX Master 3
- Dispositif d'authentification : YubiKey 5C NFC
- 2 disques réseaux:
    - Synology DS725+ ;
    - Synology DS723+ pour les backups offsite.
- Serveurs : quelques Raspberry Pi suffisent pour héberger mes services et pages publiques, comme ce site
- 2 vélos :
    - [Elops Single Speed 500](https://www.decathlon.fr/p/velo-ville-single-speed-500-gris-carbone/306292/c383m8749510), avec un support SP Connect pour le téléphone ;
    - Et un vieux vélo Peugeot de 1980 qu'un ami a retapé entièrement 🚲

## Systèmes d'exploitation

- OS principal : j'utilise NixOS avec [Lix](https://lix.systems/) car la reproductibilité est important pour moi. Ma configuration est hébergée [ici](https://github.com/thomas-bouvier/dotfiles). Mon MacBook est supporté grâce au projet [Asahi Linux](https://asahilinux.org).
- OS mobile : Android 17. Mais j'aimerais passer à [GrapheneOS](https://grapheneos.org/) dès que possible.
- VPN: [Tailscale + Mullvad](https://tailscale.com/mullvad)

## Applications mobiles

Je télécharge la plupart de mes applications sur [F-Droid](https://f-droid.org/fr/). Je n'utilise pas d'application Google étant donné qu'elles sont mauvaises (en plus de s'immiscer dans la vie privée des gens).

- Utilitaires basiques : Fossify Contacts, Fossify Phone, Fossify File Manager, Fossify Calendar, Fossify SMS Messenger, [OSS Document Scanner](https://ossdocumentscanner.akylas.fr/).
- Messages : [Signal](https://signal.org/download/)
- Filtre spam : [Saracroche](https://saracroche.org/fr/)
- Authentification à 2 facteurs : [Stratum](https://stratumauth.com/)
- Emails : [Thunderbird](https://www.thunderbird.net/fr/mobile/)
- Social : [Mu](https://eurosky.tech/products/#mu) comme client Bluesky et [phanpy](https://phanpy.social/) comme client Mastodon.
- Podcasts : [AntennaPod](https://antennapod.org/)
- Clavier : [FlorisBoard](https://florisboard.org/)
- Cartes : [Geovelo](https://geovelo.app/fr/) et [Cartes IGN](https://www.ign.fr/telechargez-application-cartographique-cartes-ign)
- Notes : [Obsidian](https://obsidian.md/)
- Porte-cartes : [Catima](https://catima.app/)
- Lecteur de flux RSS : [Flus](https://flus.fr/)
- Navigateur : [Fennec](https://f-droid.org/fr/packages/org.mozilla.fennec_fdroid/). J'utilise les extensions suivantes : [DarkReader](https://darkreader.org/), [Consent-O-Matic](https://consentomatic.au.dk/), [Ophirophox](https://ophirofox.ophir.dev/), uBlock Origin.
- Gestionnaire de mots de passe : [Bitwarden](https://bitwarden.com/)
- Launcher : [Niagara Launcher](https://niagaralauncher.app/)
- Transferts de fichiers : [LocalSend](https://localsend.org/)
- Photos : [ReFra](https://github.com/IacobIonut01/ReFra) comme galerie photo et [Immich](https://immich.app/) pour l'archivage.
- Appli SSH : [Haven](https://glasshaven.github.io/Haven/fr) pour accéder à mes serveurs en déplacement.
- Lecteur de musique : [Music Assistant](https://www.music-assistant.io/)
- YouTube : [https://m.youtube.com/](https://m.youtube.com/) en PWA.

## Applications de bureau

- Environnement de bureau : [KDE Plasma](https://kde.org/plasma-desktop/)
- Emails : [Thunderbird](https://www.thunderbird.net/fr/desktop/)
- Social : [mu.social](https://mu.social/) comme client Bluesky et [phanpy](https://phanpy.social/) comme client Mastodon
- Notes : [Obsidian](https://obsidian.md/)
- Diapositives : [Reveal.js](https://revealjs.com/)
- Lecteur de musique : [Sustain](https://open-sustain.github.io/sustain/) (très utile aussi pour les exports XDJ Rekordbox)
- Lecteur de PDFs : [MJ PDF](https://mudlej.com/projects/mj-pdf/)
- Notebooks : [marimo](https://marimo.io/)
- Navigateur : [Librewolf](https://librewolf.net/). J'utilise les extensions suivantes : [DarkReader](https://darkreader.org/), [Consent-O-Matic](https://consentomatic.au.dk/), [Ophirophox](https://ophirofox.ophir.dev/), [Iridium](https://github.com/ParticleCore/Iridium).
- Transferts de fichiers : [LocalSend](https://localsend.org/fr)

# Développement

- IDE :
    - Emacs, [ma configuration](https://github.com/thomas-bouvier/my-dotfiles/tree/main/emacs) est disponible sur GitHub ;
    - [VSCodium](https://vscodium.com/), une version de VSCode sans télémétrie
- Synchronisation du shell : [Atuin](https://atuin.sh/)
- Harnais IA: j'utilise [OpenCode](https://opencode.ai/) à l'intérieur de [Coi](https://coipond.ai/)

## Services

Je paie pour utiliser les services suivants :

- Emails : [Galae](https://www.galae.net/en/)
- Notes : [Obsidian Sync](https://obsidian.md/sync)
- Moteur de recherche : [Kagi](https://kagi.com/settings?p=billing_plan)
- Gestionnaire de mots de passe : [Bitwarden](https://bitwarden.com/)
- Modèles d'IA : un modèle poids ouverts via [Scaleway Generative APIs](https://www.scaleway.com/en/generative-apis/)
- VPN: [Tailscale + Mullvad](https://tailscale.com/mullvad)
- Sauvegardes : je délègue les sauvegardes de mon NAS au service [C2 Storage](https://c2.synology.com/en-global/storage/overview)

Je fais des donations mensuelles aux projets/personnes suivantes :

- [Asahi Linux](https://asahilinux.org/support/)
- [Signal](https://signal.org/donate/)
- [Eurosky](https://eurosky.tech/build/)
- [Daniel Micay](https://daniel.micay.dev/) pour [GrapheneOS](https://grapheneos.org/)
