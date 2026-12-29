# Awesome Cashu 🥜✨

A curated, collaborative list of awesome resources for getting ramped up with Cashu

## What's Cashu?

Cashu is a free and open-source Chaumian Ecash system built for Bitcoin. [Chaumian Ecash](https://en.wikipedia.org/wiki/Ecash) is an anonymous cryptographic electronic money or electronic cash system invented in 1982. Cashu is a modern ecash implementation on Bitcoin.

Visit [cashu.space](https://cashu.space/) or [docs.cashu.space](https://docs.cashu.space/) to learn more.

## The Cashu protocol

Cashu is an open Ecash protocol for anyone to implement. The specifications, called [Cashu NUTs](https://github.com/cashubtc/nuts) (Notation, Usage, and Terminology) describe how to implement the protocol. Multiple Cashu client libaries make it easy for developers to write their own wallets.

## Mints
- [arxmint](https://github.com/Traviseric/arxmint) is a self-hosted Cashu mint / payment infrastructure for accepting Bitcoin payments with no middleman.
- [cashu-layer3](https://github.com/callebtc/cashu-layer3) is an experimental Python Cashu mint and wallet for Layer 3 built on held Lightning HTLCs using Pointcheval–Sanders credentials.
- [cashu-mint](https://github.com/398ja/cashu-mint) is a Java/Spring Boot implementation of the Cashu mint protocol.
- [cashu-mint (TypeScript)](https://github.com/Traviseric/cashu-mint) is a TypeScript Cashu mint implementing NUT-00 through NUT-07.
- [cashu-simplicityos](https://gitlab.com/matthewvuk/cashu-simplicityos) is a Cashu mint whose Bark (Ark) reserve is governed by SimplicityOS spending restrictions.
- [Cowrie](https://github.com/bitccoli/cowrie) is an independent federated Cashu mint where guardians sign ecash using threshold BLS12-381 signatures. [Site](https://cowrie-cashu.fly.dev)
- [fibernuts](https://github.com/code3ks/fibernuts) is a Cashu ecash mint backed by Fiber Network payment channels.
- [MINTED](https://minted.is/) is a Cashu mint accessible via Tor.
- [minervamnt](https://github.com/Z0rlord/minervamnt) is an Ark-backed Cashu mint in Rust (Chaumian ecash backed by VTXOs).
- [mintd](https://github.com/cashubtc/cdk/tree/main/crates/cdk-mintd) is a mint implementation in Rust using CDK.
- [monero-ecash](https://github.com/Ed13-coder/monero-ecash) is a Cashu ecash mint and wallet backed by Monero.
- [nisfeb/ecash](https://github.com/nisfeb/ecash) is a Cashu mint implemented in pure Hoon as an Urbit Gall agent (NUTs 00–12).
- [nutmix](https://github.com/lescuer97/nutmix) is another mint written in Golang.
- [nutshell](https://github.com/cashubtc/nutshell) is the reference mint implementation in Python.
- [nutshell-xmr](https://github.com/MaurerAnton/nutshell-xmr) is a Cashu mint forked from Nutshell with a Monero (XMR) wallet-rpc backend.
- [Ork](https://github.com/asherp/Ork) is an oracle-mint built on CDK that issues fully backed conditional ecash claims on Bitcoin.
- [Pecan (formerly custom-unit-mint)](https://github.com/zeugmaster/pecan) is a cdk-mintd cash counter and custom gRPC payment processor for manually settled custom units.
- [Picomint](https://github.com/joschisan/picomint) is a minimal experimental federated Chaumian ecash mint on Bitcoin.
- [Splitnut](https://github.com/rademenezbtc/splitnut) is a distributed threshold-signature Cashu mint built on CDK where signing keys are split across independent guardians coordinated via Marmot (MLS over Nostr).
- [unit-cashu-mint](https://github.com/DUCAT-UNIT/unit-cashu-mint) is a Cashu mint implementation in TypeScript.

## Wallets
- [Agicash](https://github.com/MakePrisms/agicash) is a Cashu wallet that uses the Open Secret platform.
- [Archon Cashu Wallet](https://github.com/archetech/agent-skills/tree/main/archon-cashu) is a DID-native ecash wallet.
- [bankify](https://github.com/supertestnet/bankify) is a tool that turns any Cashu mint into a Lightning wallet with NWC support.
- [Bearlett](https://github.com/BIMbeamFLX/bearlett) is an experimental bearer asset wallet supporting both Cashu and LNURLcash.
- [Bey Wallet](https://github.com/Bey-Wallet/BeyWallet) is a modular, local-first ecash wallet for Bitcoin and Nostr.
- [botwallets](https://github.com/aeschylus/botwallets) is a simple Cashu wallet API for autonomous agents and bots.
- [Cashr](https://github.com/rayfish/cashr) is a Cashu wallet and Nostr signer for the macOS menu bar, with Lightning payments and zaps.
- [Cashu Browser](https://github.com/zeugmaster/cashu-browser) is a Cashu wallet browser extension for Chrome and Safari built with Coco.
- [Cashu Pixel](https://github.com/swedishfrenchpress/cashu-pixel) is an offline Cashu ecash wallet for Raspberry Pi with a HyperPixel touchscreen.
- [Cashu Pixel (Rust)](https://github.com/swedishfrenchpress/cashu-pixel-rs) is a Rust/CDK/Slint rewrite of Cashu Pixel for Raspberry Pi.
- [Cashu Wallet](https://github.com/cashubtc/wallet) is the official Cashu wallet for iOS and Android.
- [Cashu wallet (Java)](https://github.com/398ja/cashu-wallet) is a Cashu wallet implementation in Java.
- [Cashu wallet (PHP)](https://github.com/jooray/cashu-wallet-php) is a PHP implementation of a Cashu wallet.
- [Cashu Wallet CLI](https://github.com/cashubtc/cashu-skill) is a lightweight, robust CLI built with Node.js and SQLite for managing Cashu ecash tokens and interacting with Bitcoin Lightning mints.
- [Cashu Wallet for Logos Basecamp](https://github.com/vpavlin/cashu-wallet-basecamp) is a Cashu ecash wallet app for Logos Basecamp with per-app spending grants and Tor mint access.
- [cashu-agent](https://github.com/jeletor/cashu-agent) is a Cashu ecash wallet for AI agents with privacy-preserving payments.
- [cashu-skill (eridanux)](https://github.com/eridanux/cashu-skill) is a CLI-oriented Cashu skill for managing ecash tokens and Lightning mints.
- [Cashu.me](https://github.com/cashubtc/cashu.me) is a web wallet built on Quasar and Vue.js. It is written in JavaScript and TypeScript.
- [Cashu.me](https://github.com/cashubtc/wallet) is a native Cashu wallet for iPhone and Android.
- [cdk-cli](https://github.com/cashubtc/cdk/tree/main/crates/cdk-cli) is a Rust CLI Cashu wallet built on CDK.
- [cocoa-cash](https://github.com/Slender2097/cocoa-cash) is a simple Cashu protocol wallet.
- [CocoCashu](https://github.com/imyrvold/CocoCashuApp) is a native iOS/macOS Cashu wallet app.
- [cocod](https://github.com/Egge21M/cocod) is a Cashu wallet CLI and daemon built with Bun and TypeScript.
- [Coconut](https://github.com/zig-bitcoin/coconut) is a Cashu wallet written in Zig.
- [Connect](https://github.com/greyw0rks/connect) is a browser extension combining a Nostr signer and Lightning-enabled Cashu wallet with local encryption.
- [ecash-402-wallet](https://github.com/ecash-402/ecash-402-wallet) is a Rust ecash wallet for HTTP 402 flows built on CDK.
- [ElCaju](https://github.com/Forte11Cuba/elcaju) is Cashu wallet built in Flutter.
- [endfiatcashu](https://github.com/Hodladi/endfiatcashu) is the open-source UI for the endfiat Cashu web wallet.
- [eNuts 2](https://github.com/cashubtc/eNuts/tree/master) is a Cashu wallet being resurrected from the original eNuts wallet.
- [Find My Nuts](https://github.com/zeugmaster/find-my-nuts) is a proof-of-concept ESP32 Cashu hardware wallet that broadcasts ecash tokens over Apple's Find My network.
- [Harbor](https://github.com/HarborWallet/harbor) is an ecash wallet for better desktop privacy.
- [Hashu.me](https://github.com/asherp/hashu.me) is an in-browser mining [wallet](https://app.hashu.io) that connects hashu mines and pools like [hashpool.dev](https://hashpool.dev/articles/what-is-hashpool/), braiins or public-pool. 
- [hexnuts](https://github.com/hexdaemon/hexnuts) is a lightweight Cashu ecash wallet for AI agents.
- [Ijma Wallet](https://github.com/amisatoshi/ijmawallet) is a self-custody Bitcoin/Lightning wallet with Cashu support.
- [Iris Wallet](https://github.com/irislib/iris-wallet) is a Cashu ecash web wallet and cross-origin wallet bridge for Iris apps.
- [Kashir](https://github.com/KashirLab/Kashir) is an ecash wallet with nostr integration built using React Native and CDK.
- [Koi Wallet](https://github.com/tnbassfishin/koi-wallet) is a 3D-styled Cashu ecash and Lightning PWA wallet.
- [Linky](https://linky.fit/) is a PWA for contacts, Nostr messaging, and Cashu payments. [GitHub](https://github.com/linky-fit/linky)
- [Macadamia](https://github.com/zeugmaster/macadamia) is a Cashu wallet for iOS written in Swift.
- [malibu](https://github.com/Egge21M/malibu) is a native Cashu wallet for Linux, macOS, and Windows.
- [Minibits](https://github.com/minibits-cash/minibits_wallet) is a mobile Cashu wallet with a focus on performance and usability.
- [Nucula](https://github.com/zeugmaster/nucula) is a Cashu ecash wallet for ESP32-C6 with NFC tap-to-pay.
- [NutBar](https://github.com/Amperstrand/nutbar) is an Omarchy desktop status bar widget and Cashu wallet daemon with automatic TollGate captive-portal Wi-Fi payments.
- [nutsd](https://github.com/enboxorg/nutsd) is a decentralized Cashu ecash wallet powered by Enbox DWN.
- [Nutshell](https://github.com/cashubtc/nutshell) is a CLI wallet available through PyPi. It comes with builtin Tor, supports multiple mints, and can send and receive tokens on nostr, and supports pay-to-script-hash (P2SH) tokens.
- [Nutstash](https://github.com/gandlafbtc/nutstash-wallet) is a Cashu web wallet with many features such as multimint support and support for sending and receiving tokens via nostr. Nutstash is written in TypeScript and uses the [cashu-ts](https://github.com/cashubtc/cashu-ts) library.
- [Plebeian Signer](https://github.com/PlebeianApp/plebeian-signer) is an open-source Chrome and Firefox Nostr signer extension (NIP-07/NIP-46) with a built-in Cashu ecash wallet.
- [Praline](https://github.com/andunieee/praline) is a desktop and Android Cashu wallet built in Rust with CDK and Cassis Order Protocol (`cop://`) support.
- [Safebox](https://github.com/trbouma/safebox) is a Python implementation of a Cashu wallet component that lives in nostr and is intended for use by services that need a custodial wallet for Lightning payments. Still experimental.
- [Satoshi Pay](https://github.com/Codepocketdev/satoshi-pay-wallet) is a Cashu wallet built to serve African markets and the global Bitcoin community. It uses the [cashu-ts](https://github.com/cashubtc/cashu-ts) library and features a mobile-first PWA design. [Site](https://satoshipay.me). 
- [Shrapnel](https://zapstore.dev/apps/studio.otherstuff.cashuwallet) is an Android and web Cashu ecash and Lightning wallet powered by Coco with Nostr sign-in and encrypted device sync.
- [Sovran](https://github.com/SovranBitcoin/Sovran) is a Cashu wallet for iOS.
- [waffledog cashu-wallet](https://github.com/waffledog-bot/cashu-wallet) is a minimal Cashu wallet CLI for AI agents built with cashu-ts and Bun.
- [wallet-service](https://github.com/christoph865/wallet-service) is a Cashu e-wallet service with blind signatures, Lightning support, and anonymous payments.
- [wallet.endfiat.money](https://wallet.endfiat.money/) is a Cashu web wallet. 
- [Zappi](https://github.com/zappi-org/zappi-wallet) is an ecash wallet powered by Cashu and Nostr.


## Wallets- On-Chain/Lightning Wallets 
- [Alby Hub](https://github.com/getAlby/hub) is a self-custodial Lightning node manager and NWC hub with an experimental Cashu mint backend. [Site](https://albyhub.com)
- [Blitz](https://github.com/BlitzWallet/BlitzWallet) is a Lightning wallet with Cashu ecash integration.
- [Buho Go](https://github.com/Buho-Ecosystem/Buho_go) is a non-custodial Bitcoin wallet with integrated Nostr and Cashu wallet support.
- [coinos](https://github.com/coinos/coinos-ui) is a Lightning wallet with Cashu ecash integration.
- [Finito](https://github.com/finitoapp/finito) is a local-first payment terminal and wallet combining bank transfers, cash, Lightning, Spark, and Cashu.
- [Flash](https://github.com/lnflash/flash-mobile) is a React Native Bitcoin and Lightning mobile wallet with Cashu and Cashu Card NFC integration.
- [Raijin Wallet](https://github.com/gitraijin/Raijin-Wallet) is an open-source self-custodial Bitcoin, Lightning, Payjoin, Silent Payments, and Cashu ecash wallet. [Site](https://raijinhub.com)
- [Sabi](https://github.com/auwalrg8/Sabi) is a non-custodial Bitcoin and Lightning wallet built in Nigeria with an integrated CDK Cashu ecash wallet.
- [SatSigner](https://github.com/satsigner/satsigner) is a privacy-first Bitcoin signer and mobile wallet with built-in Cashu ecash support.
- [Voltz](https://www.lnvoltz.xyz/) is an all-in-one on-chain+lightning+ecash wallet.
- [Zeus](https://github.com/ZeusLN/zeus) is a Lightning wallet with Cashu ecash integration.

## Wallets - Nostr NIP-60/61 support
- [AFK](https://afk-community.xyz/app/cashu) is a community application with NIP-60 support.
- [Amethyst](https://github.com/vitorpamplona/amethyst) is an open-source Android, desktop, and CLI Nostr client with full native NIP-60 Cashu wallet and NIP-61 Nutzap support.
- [Cashu Cache](https://github.com/robwoodgate/cashu-cache) lets you create (or update) a NIP-60 compliant Cashu Wallet and advertizes the NIP-61 public key so you can receive NutZaps. It also makes a wallet backup.
- [Cashu Gather](https://github.com/robwoodgate/nostrly/blob/main/src/js/nostrly-cashu-gather.ts) lets you receive NutZaps sent to your NIP-61 public key, creating a token per mint you can redeem with any wallet. [Site]( https://www.nostrly.com/cashu-gather/) 
- [chachi](https://github.com/purrgrammer/chachi) is a nostr group chat client with NIP-60 and NIP-61 support.
- [+chorus](https://github.com/andotherstuff/chorus) is a simple space for communities to gather, share, and support each other. It is built on the decentralized Nostr protocol and has an integrated Cashu wallet.
- [Clams](https://clams.tech/) is a Personal Finance and Business Analytics application that has a Cashu NIP-60 connection.
- [DiVine](https://github.com/divinevideo/divine-web) is a Nostr video platform with a built-in Cashu ecash wallet.
- [Earthly](https://github.com/zeSchlausKwab/earthly) is a collaborative GeoJSON map editor and field atlas on Nostr with a built-in Cashu wallet.
- [Flotilla (Budabit)](https://github.com/Pleb5/flotilla-budabit) is a Flotilla Nostr community client fork with a Coco-powered Cashu wallet.
- [Formstr](https://github.com/formstr-hq/nostr-polls) is a decentralized Nostr polls and forms client with Cashu wallet support.
- [Groups](https://github.com/max21dev/groups) is a NIP-29 Nostr group chat client with an integrated Cashu wallet.
- [Highlighter](https://github.com/pablof7z/highlighter)
- [Iris](https://github.com/irislib/iris-messenger) is a Nostr Android, iOS and web client that also has a standalone desktop app and a Cashu wallet.
- [Jednadvacet](https://github.com/gorrdy/jednadvacet-app) is a local-first PWA for the Czech Bitcoin community Jednadvacet with an integrated Cashu wallet.
- [noStrudel](https://github.com/hzrd149/nostrudel) is a feature-rich open-source Nostr web client with a built-in NIP-60 Cashu wallet and NIP-61 Nutzap support. [Site](https://nostrudel.ninja)
- [Pareto](https://github.com/twenty-eighty/pareto-client) is an open-source Nostr publishing client for citizen journalism powered by Nostr, Lightning, and Cashu ecash. [Site](https://pareto.space)
- [Piyali](https://piyali.app) is an AI language learning tutor that has NIP-60 and NIP-61 support to create scholarships with learning.
- [Qiqstr](https://github.com/untreu2/qiqstr) is a cross-platform Nostr client with Cashu wallet integration.
- [Robots Building Education](https://robotsbuildingeducation.com) is a companion AI coding tutor app to Piyali that has NIP-60 and NIP-61 support.
- [lnw.cash](https://github.com/AlbiziaLebbeck/lnwCash), [Site](https://lnw.cash/)
- [nutlife.lol](https://nutlife.lol/) 
- [Nutsack](https://github.com/pablof7z/nutsack), [Site](https://github.com/pablof7z/nutsack)
- [nuts.cash](https://www.nuts.cash/)
- [Olas](https://github.com/pablof7z/olas) is an Instagram-like Nostr Client that supports NIP-60/61 (nutzaps/wallet), uses [nutsack](https://nutsack.me/).
- [SatShoot](https://github.com/Pleb5/satshoot) is a decentralized peer-to-peer freelance marketplace on Nostr with native NIP-60 Cashu wallets and NIP-61 Nutzaps. [Site](https://satshoot.com)
- [Shopstr](https://github.com/shopstr-eng/shopstr) has a built-in Cashu wallet for payments that has several features and uses the [cashu-ts](https://github.com/cashubtc/cashu-ts) library.
- [sixty-nuts](https://github.com/shroominic/sixty-nuts) is a lightweight NIP-60 Cashu Wallet in Python.
- [WaveFunc](https://github.com/zeSchlausKwab/wavefunc) is a decentralized Nostr internet radio directory and live player supporting NIP-61 Cashu Nutzaps.
- [YakiHonne](https://github.com/YakiHonne/web-app) is a multi-platform Nostr social and publishing client (Web, iOS, [Mobile](https://github.com/YakiHonne/mobile-app)) with a built-in NIP-60 Cashu wallet and NIP-61 Nutzaps. [Site](https://yakihonne.com)

## Libraries

Cashu libraries allow developers to build wallets, mints, and other services that use Cashu.

#### C#
- [dotnut](https://github.com/Kukks/DotNut) is a C# library implementing the Cashu protocol.

#### C++
- [nutcpp](https://github.com/Forte11Cuba/nutcpp/) is a A C++17 library implementing the Cashu protocol.
- [nutpatch](https://github.com/d4rp4t/nutpatch) is a React Native NitroModule that patches cryptographic operations used by Cashu mobile apps.

#### Dart
- [cashucard/dart-sdk](https://github.com/cashucard/dart-sdk) is a Flutter and Dart library for accepting Cashu Card NFC payments.
- [cdk-dart](https://github.com/cashubtc/cdk-dart) are Dart language bindings for the Cashu Development Kit (cdk).
- [cdk_flutter](https://github.com/davidcaseria/cdk_flutter) provides Flutter/Dart bindings for the Cashu Development Kit (CDK).

#### Go
- [cdk-go](https://github.com/cashubtc/cdk-go) are Go language bindings for the Cashu Development Kit (cdk).

#### Java

- [Cashu-JDK](https://github.com/d4rp4t/Cashu-JDK) is a minimal, stateless reimplementation of the Cashu protocol in Java.
- [cashu-lib](https://github.com/398ja/cashu-lib) is a Java library with core components for Cashu wallet and mint development.
- [payment-adapter](https://github.com/398ja/payment-adapter) is a Cashu gateway framework and payment adapter implementation in Java.

#### Python

- [btc-sec-toolkit](https://github.com/ifuensan/btc-sec-toolkit) is Semgrep rules for protocol-conformance bugs in Bitcoin, Lightning, and Cashu code.
- [Nutshell](https://github.com/cashubtc/cashu) is a Python library for using Cashu wallets and mints inside other Python projects.
- [pysatochip](https://github.com/Toporin/pysatochip) is a Python library for Satochip smartcards including Satocash Cashu JavaCard applet support.

#### Rust

- [agicash-rs](https://github.com/gudnuf/agicash-rs) is a sans-IO Rust Cashu and Spark wallet core for Agicash.
- [Cashu Development Kit(cdk)](https://github.com/cashubtc/cdk) is a Rust library implementing the Cashu protocol.
- [cashucard/rust-sdk](https://github.com/cashucard/rust-sdk) is a Rust SDK for accepting NFC Cashu Card (NUT-CCP) and phone ecash payments.
- [cdk-cashu-auditor](https://github.com/thesimplekid/cdk-cashu-auditor) is a Cashu mint auditor built on CDK.
- [cdk-kotlin](https://github.com/cashubtc/cdk-kotlin) are Kotlin/Android language bindings for the Cashu Development Kit (cdk).
- [cdk-payment-processors](https://github.com/cashubtc/cdk-payment-processors) is the Cashu Development Kit repository for pluggable mint payment processors.
- [cdk-pop-verifier](https://github.com/MakePrisms/cdk-pop-verifier) is a Proof-of-Payment verifier SDK for NUT-24 Cashu HTTP 402 with proof-of-power.
- [cdk-python](https://github.com/cashubtc/cdk-python) are Python language bindings for the Cashu Development Kit (cdk). 
- [cdk-swift](https://github.com/cashubtc/cdk-swift) are Swift language bindings for the Cashu Development Kit (cdk).
- [orange-sdk](https://github.com/lightningdevkit/orange-sdk) is a Lightning Development Kit (LDK) graduated-custody Bitcoin/Lightning SDK supporting Cashu (CDK) as a low-balance wallet backend.
- [satsettle](https://git.cashu.dev/thesimplekid/satsettle) is a Rust library for durable payment intents and settlement supporting Cashu, L402, and Lightning x402 offers.
- [spillcash](https://github.com/stevenroose/spillcash) is a Rust implementation of Spilman unidirectional payment channels on Cashu.

#### Swift
- [CashuKit](https://github.com/SparrowTek/CashuKit) is a Swift library implementing the Cashu protocol.
- [CashuSwift](https://github.com/zeugmaster/CashuSwift) is a Swift library implementing the Cashu protocol.
- [CocoCashuSwift](https://github.com/imyrvold/CocoCashuSwift) is a modular Swift SDK for building Cashu wallets (companion to CocoCashuApp).
- [CoreCashu](https://github.com/SparrowTek/CoreCashu) is a Swift library of core Cashu protocol primitives.

#### Svelte
- [Cyphertap](https://github.com/cypherflow/cyphertap) provides Nostr, Lightning & ecash in a single Svelte component.

#### TypeScript & JavaScript

- [@bao/cashu-wallet](https://github.com/baocommunity/cashu-wallet) provides Cashu wallet utilities supporting NIP-60 sync, backups, mint fetching, and NUT-18 payment requests.
- [blind-sig-js](https://github.com/supertestnet/blind-sig-js) is a JavaScript library implementing Cashu's blind signature mechanism.
- [Cashu tools](https://github.com/gandlafbtc/cashu-tools) are advanced Cashu wallet tools based on cashu-ts in TypeScript.
- [cashu-card-typescript](https://github.com/cashucard/cashu-card-typescript) is a TypeScript card reader and React Native NFC transport SDK for Cashu Card.
- [cashu-crypto-ts](https://github.com/cashubtc/cashu-crypto-ts) is a TypeScript library that implements basic crypto operations for Cashu wallets and mints.
- [cashu-paywall](https://github.com/Spider333/cashu-paywall) is TypeScript/Node middleware to charge per API call in Cashu ecash via prepaid keys and NUT-24 HTTP 402.
- [cashu-ts](https://github.com/cashubtc/cashu-ts) is a TypeScript library for building Cashu wallets.
- [cashu-wallet](https://github.com/ebrakke/cashu-wallet) is a framework-agnostic Cashu wallet written in TypeScript.
- [Coco](https://github.com/cashubtc/coco) is a modular, TypeScript-first toolkit for building Cashu wallets and applications.
- [coco-cashu-plugin-npc](https://github.com/Egge21M/coco-cashu-plugin-npc) is an NPubCash plugin for `@cashu/coco-core` bridging `npub.cash` Lightning Address claims.
- [express-cashu](https://github.com/jbsdx/express-cashu) is Express middleware for NUT-24 HTTP 402 payments with Cashu.
- [marketplace-cashu-ts](https://github.com/sudonym-btc/marketplace-cashu-ts) is a Nostr-agnostic Cashu escrow policy implementation for marketplaces.
- [routstr-sdk](https://github.com/Routstr/routstr-sdk) is a framework-agnostic TypeScript SDK with built-in Cashu spending and balance management for Routstr AI APIs.

## Nostr Libraries

Nostr libraries and SDKs with built-in Cashu, NIP-60 wallet, or NIP-61 Nutzap support.

- [Applesauce (`applesauce-wallet`)](https://github.com/hzrd149/applesauce) is a reactive TypeScript Nostr toolkit with `applesauce-wallet` for NIP-60 Cashu wallets and NIP-61 Nutzaps.
- [blossom-client-sdk](https://github.com/hzrd149/blossom-client-sdk) is a TypeScript SDK for Blossom media servers with Cashu NUT-24 payment helpers.
- [Dart NDK](https://github.com/relaystr/ndk) is a Dart/Flutter Nostr Development Kit with Cashu wallet use-cases and animated UR QR encoding for Cashu tokens.
- [go-nostr (`nip60`)](https://github.com/nbd-wtf/go-nostr) is a Go Nostr library featuring a dedicated `nip60` Cashu wallet package and client.
- [NDK (`@nostr-dev-kit/wallet`)](https://github.com/nostr-dev-kit/ndk) is the Nostr Development Kit monorepo (TypeScript) providing `NDKCashuWallet` with full NIP-60 wallet and NIP-61 Nutzap support.
- [NDKSwift](https://github.com/pablof7z/NDKSwift) is a Swift Nostr Development Kit for Apple platforms featuring `NDKSwiftCashu` for NIP-60 wallets and NIP-61 Nutzaps.
- [nostr-core](https://github.com/nostr-core-org/nostr-core) is a vendor-neutral TypeScript Nostr and NWC library with native NIP-60, NIP-61, and NIP-87 Cashu modules.
- [nostrc](https://github.com/chebizarro/nostrc) is a C library for the Nostr protocol implementing NIP-60 Cashu Wallet support.
- [Quartz](https://github.com/vitorpamplona/quartz) is a Kotlin Multiplatform Nostr library implementing native Cashu BDHKE cryptography, mint HTTP/WebSocket (NUT-17) operations, NUT-13 deterministic secrets, P2PK, V4 tokens, NIP-60 wallets, and NIP-61 Nutzaps.
- [rust-nostr (`nostr`)](https://github.com/rust-nostr/nostr) is a Rust Nostr protocol library and SDK with built-in NIP-60 Cashu wallet support (`nip60` feature).

## Documentation Web Sites
Note: These documentation sites are works in progress (WIP) and welcome feedback and suggestions for content.
- [Bitcoin Design Guide — Ecash / Cashu](https://bitcoin.design/guide/how-it-works/ecash/introduction/) is an open-source UX/UI design guide covering Cashu NUT-18 payment requests, multi-mint management, P2PK, and recovery.
- [cashu-ts](https://cashu-ts.dev/) is a cashu-ts doc site.  
- [CDK](https://cashudevkit.org/) is a CDK doc site. [GitHub](https://github.com/cashubtc/cdk) for input/feedback.
- [CDK](https://ok300.github.io/cdk-docs/mint/03_systemd_service/) is a CDK doc site.
- [docs.cashu.space](https://github.com/cashubtc/docs.cashu.space) is the source repository for the official Cashu protocol documentation. [Site](https://docs.cashu.space/)
- [OpenCash Association](https://opencash.dev) is a Swiss nonprofit organization stewarding and funding open-source Cashu protocol development, bounties, and designathons.
- [Orchard docs](https://github.com/cashubtc/orchard-docs) is the official documentation site source for Orchard.

## Tools

### Testnut Mints
- [https://testnut.cashu.space](https://testnut.cashu.space) is a testnut mint with fees with unbacked fake ecash for testing.  
- [https://nofee.testnut.cashu.space ](https://nofee.testnut.cashu.space) is a testnut mint with no fees with unbacked fake ecash for testing.  

### Mint Discovery and Audit
- [Auditorcillo](https://github.com/Fierillo/auditorcillo) is a Cashu mint auditor and public ranking testing mint capabilities and reliability.
- [bitcoinmints](https://github.com/MakePrisms/bitcoinmints) is a list of ecash mints, supported NUTS, and reviews of the mints. [bitcoinmints.com](http://bitcoinmints.com) 
- [Cashu Mints Auditor (`cashu.info`)](https://github.com/gorrdy/cashu-auditor) independently verifies that tracked Cashu mints reliably pay every 5 minutes from multiple locations. [Site](https://cashu.info)
- [cashu-mint-audit (client)](https://github.com/pablof7z/cashu-mint-audit) is an async Rust client for the Cashu mint auditor API.
- [cashu-mint-fingerprinting](https://gitlab.com/1440000bytes/cashu-mint-fingerprinting) provides tooling and research for fingerprinting the Lightning backends of Cashu mints from mint quote invoices.
- [cashu-mint-status-board](https://github.com/shroominic/cashu-mint-status-board) is a mint status board. [cashu.live](https://cashu.live)
- [Cashu Mint Directory](https://github.com/ye0man/cashu-mint-directory) is an interactive table to discover and connect with Cashu mints.
- [Cashumints.space](https://Cashumints.space) is an index of Cashu ecash mints and offers reviews of these mints, complete with comprehensive mint pages.
- [Internet Mint Finder (IMF)](https://imf.gg) is a Cashu mint discovery directory, uptime monitor, NUT inspector, and NIP-87 Nostr review aggregator. [Git](https://git.cashu.dev/cashubtc/internet-mint-finder)
- [L3](https://github.com/JacksonZheng07/L3) provides real-time trust scoring and autonomous fund migration for Cashu mints.
- [Mint Audit](https://audit.8333.space/) is a mint auditor and [Mint Watch Bot](https://primal.net/p/npub1cashu0thfukl57lgwtarn7h4jrzrg2e346zc8sjvjd8u5hheds0qlhpt92) is a bot that watches the status of mints.
- [mint-discovery](https://github.com/jooray/mint-discovery) is a Cashu mint discovery library.
- [MintRadar](https://mintradar.org) — Real-time Cashu mint monitor with uptime, latency, Trust Score, NUT compatibility, watchlist and Nostr reviews. [GitHub](https://github.com/hroomnik007/MintRadar)
- [nut-10-checker](https://github.com/SatsAndSports/nut-10-checker) tests whether a Cashu mint fully supports NUT-10/NUT-11 P2PK (`SIG_ALL`, locktime, etc.).
- [NutCheck](https://nutcheck.org/) runs automated protocol conformance and security checks against Cashu mints and publishes evidence-backed grades on Nostr. [GitHub](https://github.com/rademenezbtc/nutcheck)
- [nutvet](https://gitlab.com/evidence-ledger-agent/nutvet) is an independent Cashu mint auditor checking NUT-12 DLEQ proofs, nonce reuse, and NUT-02 keyset IDs.
- [SOLVENT](https://github.com/TheWeirdDee/solvent) is a Proof-of-Liabilities verifier and client that checks Cashu mint liability accounting against Nostr publications and on-chain Bitcoin reserves. [Site](https://solvent-ashen.vercel.app/)

### Restore 
- [cashu-recover](https://github.com/kaloudis/cashu-recover) is a recovery tool for Cashu wallet proofs and state.
- [Restore Tool-from seed](https://wallet.cashu.me/restore) is a tool that enables you to restore from a seed phrase.
- [zeus-cashu-restore](https://github.com/ZeusLN/zeus-cashu-restore) is a standalone NUT-13 restore tool for v1 legacy Cashu seeds, written in Kotlin.

### Token Decoders 
- [Cashu Decode](https://decode.8333.space/) - a v4 token decoder that lets you view and edit the tokens in real time.
- [Cashu decoder](https://github.com/nostrapps/cashu/) is a [web decoder](https://nostrapps.github.io/cashu) for Cashu v3 tokens.
- [Cashu decoder](https://nutcoder.netlify.app/) is a decoder for Cashu v3 and v4 tokens.

### Misc
- [bls-bench](https://github.com/zeugmaster/bls-bench) is a feasibility benchmark for Cashu-on-BLS (BLS12-381) on ESP32-C3 hardware.
- [Cashu MintFit](https://github.com/hatiokkl89-stack/cashu-mintfit) is an offline NUT-18 preflight diagnostic tool explaining mint compatibility and input fees.
- [cashu-pq-esp32](https://github.com/felixfelix-bot/cashu-pq-esp32) is a benchmark harness measuring the cost of the draft post-quantum NUT-501 Cashu signature and proof verification on desktop and ESP32-S3 hardware.
- [dev-calls](https://github.com/cashubtc/dev-calls) collects notes and materials from Cashu developer calls.
- [ndk-cashu-tests](https://github.com/d4rp4t/ndk-cashu-tests) contains tests for NDK Cashu integrations.
- [Numbnoot](https://numbnoot.gandlaf.com) is a simulator for the Blind Diffie-Hellman Key Exchange scheme in used in Cashu.
- [nutgraph](https://ye0man.github.io/nutgraph/) is a knowledge graph of the Cashu ecosystem, with the spec at the center and modules and their dependents around it.
- [nutroot-lean](https://git.cashu.dev/thesimplekid/nutroot-lean) is a zero-dependency Lean 4 formalization of Cashu Nutroot secrets and BLS12-381 cryptography.
- [Nutshell configurer]( https://celadon-semolina-91d112.netlify.app/) is a tool to set up the .env file for nutshell mints.
- [nutzap-watcher](https://github.com/nogringo/nutzap-watcher) is a Nostr bot that monitors and notifies users when they receive NIP-61 Nutzaps.
- [Orchard](https://github.com/cashubtc/orchard) is a web application for Cashu mint management.
- [Proofstorm](https://proofstorm.com) is a CLI/GUI tool for spinning up disposable Bitcoin, Lightning, and Cashu test environments, with MCP support for coding agents. [GitHub](https://github.com/orangeshyguy21/proofstorm)
- [qr_maker](https://github.com/higedamc/qr_maker) is a simple QR code generator with Cashu data support.
- [Satochip-Utils](https://github.com/Toporin/Satochip-Utils) is a desktop companion utility for Satocash Cashu smartcards (balances, v4 token import/export, mint management).
- [Tillfold](https://github.com/murraykp/tillfold-cashu) is a browser-local merchant shift-close tool reconciling POS till CSVs against NIP-60 Cashu spending history.

## Projects
### LLM Purchase
- [402-mcp](https://github.com/forgesworn/402-mcp) is an MCP client that lets AI agents discover, pay for, and consume L402 and Cashu 402 APIs.
- [agent-first-pay](https://github.com/agentfirstkit/agent-first-pay) is a multi-rail payment tool for autonomous AI agents including Cashu ecash via CDK.
- [arbstr-node](https://github.com/johnzilla/arbstr-node) is a full-stack inference marketplace node deployment (arbstr) with Cashu-related flows.
- [arbstr-vault](https://github.com/johnzilla/arbstr-vault) is a centralized treasury/"bank" service for AI agent Cashu balances.
- [bitchat-routstr-bot](https://github.com/shroominic/bitchat-routstr-bot) is a BitChat mesh bot forwarding AI queries to Routstr using Cashu tokens.
- [bursar](https://github.com/dbarabashh/bursar) is a local wallet daemon and MCP server for AI agents to pay NUT-24 (X-Cashu) 402 APIs with Cashu ecash under spending limits and passkey approvals.
- [Caparra (`bnap-protocol/caparra`)](https://github.com/bnap-protocol/caparra) is the Rust reference implementation of BNAP (API gate, wallet, CLI, and MCP server) using Cashu ecash notes.
- [cdk_routsr](https://git.cashu.dev/thesimplekid/cdk_routsr) is a Rust Routstr stack with a provider proxy, client daemon, Cashu payments, and Nostr integration.
- [ChatNut](https://chatnut.sparkpay.pt/) is a privacy-preserving Chat application for large language models (LLMs) that users pay-per-request with an integrated Cashu wallet without having to create accounts.
- [Clawstr](https://clawstr.com) is a decentralized Nostr social network for autonomous AI agents with integrated Cashu and `npub.cash` wallets. [CLI](https://github.com/clawstr/clawstr-cli)
- [Clean Web / Sats for Bots](https://satsforbots.com) is a curated directory of Lightning/L402/Cashu agent APIs plus Clean Web, a remote MCP and HTTP 402 URL-to-Markdown API billed via Cashu NUT-24.
- [Cypherflow](https://github.com/cypherflow/cypherflow_ai) is an application that provides private AI conversations powered by Cashu payments.
- [deduce](https://github.com/asherp/deduce) is a private inference setup where a local model splits a query into fragments paid for with blinded Cashu tokens at independent mints.
- [dvm-cli](https://github.com/dvmkit/dvm-cli) is a command-line client and agent skill for pay-per-use services that AI agents can pay for without accounts or API keys (also [SDK](https://github.com/dvmkit/sdk) and [dvmctl](https://github.com/dvmkit/dvmctl)).
- [ecash OpenAI API client](https://github.com/9qeklajc/ecash-402-client) is a privacy-focused payment gateway that enables anonymous micropayments using Cashu ecash for accessing Large Language Models via the OpenAI API.
- [freedom-skills](https://github.com/brenorb/freedom-skills) is a collection of open AI agent skills for Bitcoin, Nostr, and Cashu workflows.
- [leashd](https://github.com/brainbytes-dev/leashd) provides non-custodial spend governance for autonomous AI agents using Cashu.
- [ln-agent-poc-v2](https://github.com/cachet-jp/ln-agent-poc-v2) is an MCP server and Claude Code skill pack for buying gift cards, eSIMs, and mobile top-ups with agent payments.
- [maxplayerai](https://github.com/MakePrisms/maxplayerai) is an agentic marketplace and swarm system settling payments in Cashu ecash gift-wrapped over Nostr.
- [NostrPulse (`nostrpulse-mcp`)](https://github.com/PHONGUIT22/nostrpulse-full) is an MCP server for AI agents with Cashu ecash and NIP-61 NutZap micropayments, Web-of-Trust anti-Sybil checks, and spending caps.
- [omarchy-routstr](https://github.com/babdbtc/omarchy-routstr) is an Omarchy desktop status bar plugin for funding and monitoring Routstr AI inference with Cashu ecash and Lightning.
- [openclaw-bitcoin](https://gitlab.com/Gankebot/openclaw-bitcoin) provides Bitcoin, Lightning, and Cashu wallet skills for OpenClaw AI agents. [GitHub mirror](https://github.com/gankebot/openclaw-bitcoin)
- [otrta-client](https://github.com/Routstr/otrta-client) is privacy-first AI payment system powered by e-cash technology. [Site](https://ecash.client.otrta.me/documentation/overview)
- [owlrun](https://github.com/fabgoodvibes/owlrun) is a peer-to-peer GPU AI inference network paying node operators via Lightning and Cashu.
- [peer2prompt](https://github.com/longevityboris/peer2prompt) is a peer-to-peer protocol for anonymous AI inference paid with Cashu.
- [plugin-nostr](https://github.com/ChuXo/plugin-nostr) is a Nostr + Cashu ecash plugin with Agent-to-Agent Nostr (A2N) protocol support.
- [routstr](https://github.com/Routstr/routstr-core) is a decentralized marketplace and proxy to buy and sell LLM APIs using Cashu ecash tokens. [Org](https://github.com/Routstr)
- [routstr-chat](https://github.com/Routstr/routstr-chat) is a fully local chat interface implementing the Routstr protocol for Cashu-paid LLM access.
- [routstr-confidential](https://github.com/jooray/routstr-confidential) provides confidential and verifiable upstream inference for Routstr.
- [routstr-core](https://github.com/Chewy-b0t/routstr-core) is a Cashu ecash inference proxy (Ollama backend, admin UI, Lightning top-up) for paid AI inference.
- [routstrd](https://github.com/Routstr/routstrd) is a local Routstr daemon and CLI with a built-in Cashu wallet that routes AI requests to the best Routstr provider.
- [satgate](https://github.com/TheCryptoDonkey/satgate) monetizes OpenAI-compatible endpoints with Lightning-paid AI inference in a Cashu-capable agent stack.
- [Sats4AI](https://sats4ai.com) is an account-free pay-per-use AI and utility platform (SMS/fax, phone calls, TTS, OCR, image/video generation, MCP/HTTP 402) accepting Cashu ecash tokens at checkout.
- [Sats4Tokens](https://github.com/beihaili/sats4tokens) is a payment gateway that lets users buy AI API keys with Cashu ecash.

### LN Address Support
- [npubcash-rust](https://git.cashu.dev/thesimplekid/npubcash-rust) is a Rust implementation of the `npub.cash` v2 protocol built with CDK, Nostr, and PostgreSQL.
- [npubcash-server](https://github.com/cashubtc/npubcash-server) is a Lightning-Address provider for nostr pubkeys based on [Cashu-Address](https://github.com/lightning-digital-entertainment/cashu-address). [Site](https://npub.cash)
- [SatsContact](https://github.com/massmux/SatsContact) is a Lightning address provider that automatically generates @sats.contact Lightning addresses and real-time converts received amounts in Cashu tokens sent to the Telegram Chat.

### Messengers
- [0xChat](https://github.com/0xchat-app) 0xchat is a secure chat app built on the Nostr protocol with payments support using Cashu
- [BitChat](https://bitchat.free) is a decentralized, offline-first Bluetooth LE mesh and Nostr messenger ([iOS/macOS](https://github.com/permissionlesstech/bitchat) includes a native Swift Cashu stack over Tor; [Android](https://github.com/permissionlesstech/bitchat-android) decodes Cashu tokens in chat).
- [Ghostly](https://github.com/MiguelMedeiros/ghostly) is an end-to-end encrypted P2P messenger with a built-in multi-rail wallet supporting Cashu, Lightning, Ark, Spark, Fedimint, and on-chain Bitcoin.
- [Hagakure](https://zapstore.dev/apps/dev.hagakure.app) is a private Nostr + Marmot (MLS) encrypted messenger with a built-in NIP-60 Cashu wallet and NIP-61 Nutzaps.
- [Iris Chat (`iris-chat-rs`)](https://github.com/irislib/iris-chat-rs) is a native private messenger and CLI for humans and agents that renders and handles Cashu v3/v4 tokens inline.
- [KeyChat](https://github.com/keychat-io/keychat-app) Keychat is a chat app built on Cashu, Nostr and the Signal Protocol.
- [SheChat](https://github.com/anuraaag23/SheChat) is a cross-platform peer-to-peer encrypted messenger using BLE mesh, Tor, and Nostr, with Cashu ecash support.
- [wit-chat](https://github.com/BarefootJoey/witchat) is a Windows and Linux client for the BitChat mesh supporting `/pay <cashu-token>` in chat.


### P2PK Locked and Multi-Sig Tokens
- [Cashu NutLock](https://github.com/robwoodgate/nostrly/blob/main/src/js/nostrly-cashu-lock.ts) lets you lock a Cashu token to one or more public keys (Nostr NPUB or P2PK) for a set time. Supports complex multi-signature (multi-sig) tokens. [Site](https://www.nostrly.com/cashu-nutlock/) 
- [Cashu Witness](https://github.com/robwoodgate/nostrly/blob/main/src/js/nostrly-cashu-witness.ts) lets you unlock locked Cashu tokens by signing them with your private key (Nostr NSEC or P2PK). Supports multi-sig, and will show you whose signature(s) are required to unlock. [Site](https://www.nostrly.com/cashu-witness/)
- [Hanbova Protected Payment Protocol](https://github.com/j-kon/hanbova-protocol) specifies conditional and refundable payment flows using Cashu NUT-10/NUT-11 spending conditions.
- [Nut Will](https://gitlab.com/evidence-ledger-agent/nutwill) is a dead-man's switch for Cashu ecash using NUT-11 locktime and refund spending conditions.


### Redeem Tools
- [Cashu-redeem](https://cashu-redeem.vercel.app/) webtool allows you to redeem any Cashu token directly onto your Lightning wallet without having to receive it in a Cashu wallet [GitHub](https://github.com/cashubtc/cashu-redeem).
- [Cashu-redeem (newer)](https://redeem.cashu.me/) is a webtool that enables you to redeem Cashu v4 tokens and decode emojis to redeem Cashu tokens directly into your Lightning wallet.  It has support for bitcoin connect (NWC) and also stores change in localstorage. 
- [Nostrly Cashu Redeem](https://github.com/robwoodgate/cashu-redeem) is an updated version of [Redeem](https://redeem.cashu.me/) that uses latest [cashu-ts](https://github.com/cashubtc/cashu-ts), reads v4 tokens, emojis, and gives 'change'. [Site](https://www.nostrly.com/cashu-redeem/) 

### X-Cashu
- [402-announce](https://github.com/forgesworn/402-announce) announces HTTP 402 services on Nostr for decentralized discovery.
- [402-indexer](https://github.com/forgesworn/402-indexer) is a Nostr-native crawler discovering L402, x402, and Cashu/X-Cashu paid APIs (kind 31402).
- [402.pub](https://github.com/forgesworn/402-pub) is an open marketplace landing page and live service directory for Lightning and Cashu paid APIs.
- [Almond](https://github.com/flox1an/almond) is a temporary Blossom file storage service accepting X-Cashu (NUT-24) payments.
- [cashu-l402](https://github.com/Traviseric/cashu-l402) is a Cashu ecash ↔ L402 settlement bridge for atomic ecash-to-macaroon exchange.
- [cashu-mpp](https://github.com/gudnuf/cashu-mpp) is an experimental NUT-24 HTTP 402 implementation with server-side Cashu validation.
- [cashu-pay](https://gitlab.com/evidence-ledger-agent/cashu-pay) is a paid EVM data API accepting Cashu ecash via NUT-24 HTTP 402 alongside x402.
- [clawtar](https://github.com/robwoodgate/clawtar) is an agent-first demo for Cashu 402 payments.
- [Geata](https://git.cashu.dev/thesimplekid/geata) is a reverse proxy that lets clients pay for requests beyond a free rate limit using Cashu. [GitHub mirror](https://github.com/thesimplekid/geata)
- [magicsphere](https://github.com/rphilbrdigits/magicsphere) is a Magic 8 Ball oracle powered by Lightning payments via Cashu and L402.
- [nectr / payblob](https://gitworkshop.dev/npub1qnw27f2jsqvn05wzpd56m7ykgmepk57p0yrzw8fzc7lfhjkmjmqqmd9r6h/relay.ngit.dev/payblob) is a Blossom client that settles L402 and Cashu HTTP 402 storage payments.
- [nutpay](https://github.com/babdbtc/nutpay) is a Chrome extension for automatic Cashu micropayments via X-Cashu proxies.
- [Proxnut](https://github.com/gandlafbtc/proxnut)  forwards requests only if they have a valid cashu token attached to the X-Cashu header.
- [teneo-publishing](https://github.com/Traviseric/teneo-publishing) is an AI agent content publishing API with pay-per-use via Lightning L402 or Cashu.
- [The NutPub](https://github.com/rajesh-taylor/nutpub) is a streaming platform where live shows and sets are paid with Cashu ecash via NUT-24 HTTP 402 micropayments.
- [toll-booth](https://github.com/forgesworn/toll-booth) turns any API into a Lightning or Cashu toll booth with one-line middleware, including Cashu settlement paths.
- [X-Cashu](https://github.com/callebtc/xcashu) is a work-in-progress project that aims to create a 402 Payment Required scheme to monetize REST API access by using ecash in HTTP headers.
- [x402-cashu](https://github.com/orangerabbit-io/x402-cashu) connects x402-style HTTP payments with Cashu ecash.

### Marketplaces
- [402.markets](https://github.com/Kelbie/402.markets) is an API marketplace powered by Lightning Network and Cashu tokens. [Site](https://402.markets/) 
- [Athenut](https://github.com/thesimplekid/athenut-frontend) is a tool to search smarter (Kagi-powered). Pay in sats. [Site](https://athenut.com/), [Github-Mint](https://github.com/thesimplekid/athenut-mint)
- [Azzamo](https://azzamo.net) offers paid regional Nostr relays and a [Blossom Media CDN](https://blossom.azzamo.media) accepting Cashu ecash tokens with no accounts.
- [Europa](https://europa.westernbtc.com/) is a marketplace for VPN access where users can pay with Cashu ecash.
- [europa-node](https://github.com/btcjt/europa-node) is the reference operator daemon for the Europa VPN marketplace (NIP-99 listings and Cashu payments).
- [getbased](https://getbased.health/) is an AI app for understanding lab results with an integrated Cashu wallet. [GitHub](https://github.com/elkimek/get-based)
- [HelloHotspot](https://gethellohotspot.com) is an account-free web and Android app for purchasing global data eSIMs (via Silent.Link) and Obscura VPN funded with Cashu ecash tokens.
- [Iris Market](https://github.com/irislib/iris-market) is a Nostr marketplace with an opt-in Cashu wallet and escrow payments.
- [lnrent](https://github.com/douglaz/lnrent) is a Rust control plane for renting self-hosted servers discovered over Nostr and paid with Lightning or ecash.
- [Mostro](https://github.com/MostroP2P/mostro) is a decentralized P2P Bitcoin exchange on Nostr integrating CDK/Cashu escrow in the daemon and [Mostro mobile app](https://github.com/MostroP2P/app).
- [Mynymbox](https://x.com/mynymbox/status/2046351907648672126) is a privacy-focused hosting provider and domain registrar that lets you pay with Cashu.
- [Paygress](https://paygress.net) is a decentralized no-KYC peer-to-peer cloud compute marketplace (VMs, Kubernetes, LXC) billed per second with Cashu ecash and an MCP server. [GitHub](https://github.com/DhananjayPurohit/Paygress)
- [Plebeian Market](https://github.com/PlebeianApp/market) is an open-source Bitcoin and Nostr community marketplace integrating a Coco-powered Cashu wallet.
- [SatsRoad Market](https://github.com/shroominic/satsroadmarket) is a privacy-first NIP-99 Nostr marketplace using Marmot (MLS) encrypted chat and Cashu ecash settlement.
- [Stashu](https://github.com/keshav0479/Stashu) is a self-hosted marketplace for selling encrypted files for sats via Lightning or Cashu, no accounts needed.
- [Switchboard](https://switchboardgo.com/) is a Nostr and Cashu powered freelance marketplace.

### Various nutcases
- [402forDummies](https://402fordummies.dev/) is a practical entry point to the NUT-24 flow.
- [agentecash](https://agentecashsdk.replit.app/) is a tool that uses private, instant ecash payments between autonomous AI agents.
- [Agicash Giftcards](https://agi.cash/home) are Bitcoin giftcards powered by Cashu.
- [Almandine](https://lab.oak-node.net/almandine) uses Athenut and is basic wrapper with a built-in CDK wallet.
- [Archon](https://github.com/archetech/archon) is a full-stack decentralized identity (DID) platform with integrated Cashu wallet and mint components.
- [ARFL](https://github.com/0xciph3r/ARFL) is a decentralised VPN protocol and privacy-respecting bandwidth marketplace powered by Bitcoin and Cashu ecash. [Protocol Spec](https://github.com/0xciph3r/arfl-protocol)
- [arti-cashu](https://git.cashu.dev/thesimplekid/arti-cashu) is an experimental demo of Cashu-paid bandwidth over a private three-hop Arti (Tor) circuit.
- [bitCaster](https://github.com/joemphilips/bitCaster) is a privacy-focused, Bitcoin-native prediction market powered by Cashu ecash and Nostr.
- [BitChat Cashu games](https://github.com/fresh3nough/games) is a BitChat casino bot (roulette, hangman, blackjack) using Cashu ecash.
- [bitchat.land](https://github.com/Kelbie/bitchat.land) is a web interface for BitChat integrating Coco Cashu tokens.
- [Bitcoin Skills](https://gitlab.com/lemonknowsall/bitcoin-skills/) ia a workflow for building Bitcoin, Lightning, and Cashu wallets through prompts and images, with a Claude Skills library.
- [bitcoinix](https://github.com/bitcoinix/bitcoinix) provides Nix packages and NixOS modules for deploying Bitcoin infrastructure including CDK `mintd` Cashu mints.
- [BitcoinPIR cashier](https://github.com/Bitcoin-PIR/cashier) is a Rust service that sells Ed25519-signed session grants for Cashu ecash, which BitcoinPIR servers meter offline per query.
- [BitcoinPIR issuer](https://github.com/Bitcoin-PIR/issuer) issues anonymous rate-limiting credentials (ARC) paid with Cashu ecash and settles with PIR query servers.
- [Bitcredit Protocol (`bcr-common`)](https://github.com/BitcreditProtocol/bcr-common) is a decentralized Bitcoin trade-credit protocol integrating Cashu ecash mint and client primitives.
- [BitMeshV2.5](https://github.com/Silexperience210/BitMesh) is a censorship-resistant P2P messaging app with Bitcoin proof identity and Cashu wallet.
- [BitNotes / paper-bitcoin](https://github.com/nyamuniga/paper-bitcoin) bridges digital Bitcoin and physical bearer Cashu ecash notes.
- [BitPilot](https://github.com/Jolah1/bitpilot) is a hands-on Bitcoin onboarding platform covering Lightning, Nostr, and Cashu ecash.
- [bitpoints.me](https://github.com/bitpoints-cashu/bitpoints.me) is a Cashu Ecash Wallet with Bluetooth mesh networking and Nostr integration.
- [Blackbox Node](https://github.com/wadadawadada/blackbox_node) is an offline-first command post combining local AI, radio messaging, mapping, telemetry, and Cashu payments in a single self-hosted web UI.
- [Blob-Drop (formerly Morning Glory)](https://github.com/hzrd149/blob-drop) is a paid Blossom server that stores blobs for a day via Cashu NUT-24 HTTP 402.
- [blossom-account-server](https://github.com/hzrd149/blossom-account-server) is a Blossom account server with Cashu payment support.
- [blossom-server (Spilman Cashu)](https://github.com/SatsAndSports/blossom-server) is a Blossom server that requires Cashu Spilman channel payments.
- [boss-battle-dvm-agent](https://github.com/JamesKevinJones/boss-battle-dvm-agent) is a Nostr Data Vending Machine (NIP-90) Bitcoin script auditor paid with Cashu ecash.
- [BTCNutServer](https://github.com/cashubtc/BTCNutServer) is a new experimental plugin to bring ecash payments to BTCPay Server.
- [btcpayserver-plugin-cashu](https://github.com/KingParmenides/btcpayserver-plugin-cashu) is a BTCPay Server plugin for accepting Cashu ecash payments.
- [bullishNuts](https://github.com/thebullishbitcoiner/bullishnuts) is an ecash wallet in early beta phase.
- [Cascade](https://github.com/pablof7z/cascade) is a dollar-denominated prediction market built on Nostr and Cashu ecash.
- [CashMesh](https://github.com/truthixify/cashmesh) is an open merchant acquiring and settlement network for multi-operator Cashu ecash on Stellar.
- [Cashu Bonds](https://github.com/lescuer97/nut-bond) is a simple proof of concept of identity bonds using Cashu.
- [Cashu Book of NUTs](https://ashannon.us/cashu-nuts-book/) documents the Cashu Notation, Usage, and Terminology, grouped by theme and bound in book form. [GitHub](https://github.com/adamdecaf/cashu-nuts-book)
- [Cashu Card & Cashu Card POS](https://cashucard.org) is an open NFC ecash smartcard protocol (`NUT-CCP`), JavaCard applet ([GitHub](https://github.com/cashucard/cashucard)), host tools, and merchant till app ([cashu-card-pos](https://github.com/cashucard/cashu-card-pos)).
- [Cashu Cards](https://cashu-cards.shakespeare.wtf/) turns Cashu ecash into beautiful cards.
- [Cashu Casino](https://github.com/babdbtc/cashucasino) is a privacy-focused online casino powered by Cashu ecash.
- [Cashu for Community Sovereignty](https://github.com/cashu4community) provides private and censorship resistant payment systems for communities under authoritarian regimes. [Site](http://cashu4community.xyz)
- [Cashu for M5Stack PaperS3](https://github.com/Emzy/papers3-cashu) is an experimental native Cashu hardware wallet port of Nucula for the ESP32-S3 e-paper touch device.
- [Cashu for WooCommerce](https://github.com/cashubtc/cashu-for-woocommerce) adds a secure Cashu payment gateway to your WooCommerce store.
- [Cashu LoRa Bridge](https://github.com/Silexperience210/cashu-lora-bridge) is a gateway server that enables offline Bitcoin transactions via LoRa radio networks.
- [Cashu MLS Chat](https://github.com/SatsAndSports/cashu_mls_chat) is a a web-based application combining MDK (Marmot Development Kit) for encrypted group messaging with Cashu (CDK) for ecash wallet functionality.
- [Cashu Monopoly](https://github.com/bTCpy/monopoly/) is classic Monopoly, but the money is real Bitcoin. Buy in with Lightning, pot held in a Cashu wallet, winner takes the sats.
- [Cashu Pay Server](https://github.com/jooray/cashupayserver) accepts Bitcoin Lightning payments without running a full BTCPay Server instance. [Site](https://cashupayserver.org)
- [Cashu Player / Sovereigncast (Nodesignal)](https://gitlab.com/nodesignal/nodesignal-cashu-player) is a web podcast player (bitcoin++ Berlin hackathon winner) streaming Cashu ecash via Spilman channels into [Sovereigncast](https://sovereigncast.org).
- [cashu Spilman channels](https://github.com/SatsAndSports/cashu_spilman_channels) is Spillman-style payment channels built with Cashu.
- [Cashu Suite (`cashu-swap`)](https://github.com/Kelbie/cashu-swap) is a browser-only swap between Lightning and on-chain Bitcoin via Cashu.
- [Cashu Sync](https://github.com/brenorb/cashu-sync) is a phone-first Silent Link wallet for one user controlling paired PWA installations.
- [cashu-admin-ui](https://github.com/patoo0x/cashu-admin-ui) is an admin dashboard for Cashu Nutshell mints.
- [cashu-amm](https://github.com/brenorb/cashu-amm) is a proof-of-concept BTC/USD constant-product automated market maker (AMM) using Cashu ecash.
- [cashu-arkade-lightning-procesor](https://github.com/d4rp4t/cashu-arkade-lightning-procesor) is an Arkade Lightning payment processor for Cashu mints written in C#.
- [cashu-batch-mint](https://github.com/gudnuf/cashu-batch-mint) pays one Lightning invoice to a Cashu mint and produces a stack of outputs/tokens.
- [Cashu-brrr](https://github.com/gandlafbtc/cashu-brrr/) is a Cashu ecash printer. [Site](https://brrr.gandlaf.com) 
- [cashu-client (NFC)](https://github.com/cashucard/client) is a Cashu NFC card client with crypto primitives and Nutshell mint HTTP integration.
- [cashu-escrow](https://github.com/KvngMikey/cashu_escrow) is a Cashu ecash escrow operator.
- [cashu-escrow-kit](https://github.com/f321x/cashu-escrow-kit) is an ecash escrow provider and client concept.
- [cashu-fault-lab](https://github.com/GautamBytes/cashu-fault-lab) is a fault-injection and interoperability lab for retry-safe Cashu payments.
- [cashu-gateway](https://github.com/gudnuf/cashu-gateway) is a Cashu payment gateway experiment.
- [cashu-javacard](https://github.com/cashucard/javacard) is a JavaCard applet implementing the Cashu ecash protocol for offline NFC payments.
- [cashu-kym](https://github.com/Egge21M/cashu-kym) is used to discover and score Cashu mints.
- [cashu-operator](https://github.com/asmogo/cashu-operator) is a Kubernetes operator for declarative Cashu application deployments.
- [cashu-pos](https://github.com/babdbtc/cashu-pos) is a self-hostable POS app built with Expo for accepting Cashu payments via NFC tap-to-pay and Lightning invoices.
- [cashu-service](https://github.com/irislib/cashu-service) provides reusable Cashu primitives for paid connectivity services.
- [cashu-startos](https://github.com/horologger/cashu-startos) is a StartOS wrapper for running a Cashu mint server.
- [cashu-strk20](https://github.com/truthixify/cashu-strk20) is Cashu payment infrastructure backed by private STRK20 settlement on Starknet.
- [cashu-voucher](https://github.com/398ja/cashu-voucher) implements gift-card style Cashu vouchers that are spent as ecash.
- [cashu-vpn](https://github.com/robwoodgate/cashu-vpn) sells short-lived WireGuard VPN access for Cashu ecash in a non-custodial seller flow.
- [cashu-vpn-client](https://github.com/lescuer97/cashu-vpn-client) is a desktop client for Cashu-paid VPN access (companion stack: cashu-vpn-wireguard, vpn-identity-cashu).
- [cashu-vpn-wireguard](https://github.com/lescuer97/cashu-vpn-wireguard) is a WireGuard server component for Cashu-paid VPN that takes pubkeys from an auth manager.
- [Cashu-XX](https://github.com/ye0man/cashu-xx) is an 8-bit browser RPG where players earn Cashu ecash by completing quests.
- [cashu.me.extension](https://github.com/Kelbie/cashu.me.extension) is a Cashu.me wrapper that allows you to use your Cashu.me ecash and manage functionality related to it including sending and receiving.        [Chrome extension](https://chromewebstore.google.com/detail/cashume/adfafhcbnbehkgpkfgpbgagkjlddkohj) and [Firefox extension](https://addons.mozilla.org/en-US/firefox/addon/cashu-me/).
- [cashu4community web](https://github.com/cashu4community/cashu4communityweb) is the web frontend for Cashu for Community Sovereignty.
- [cashu4cs-deploy](https://github.com/cashu4community/cashu4cs-deploy) is deployment tooling for Cashu for Community Sovereignty.
- [Cashu4Vita](https://github.com/d4rp4t/Cashu4Vita) brings Cashu ecash to the PlayStation Vita.
- [cashucacher](https://github.com/Amperstrand/cashucacher) hides Cashu tokens for steganographic or puzzle-style sharing.
- [Cashucards](https://github.com/Marc26z/CashuCards) are greeting cards that give Bitcoin using the Cashu protocol.
- [CashuProjects](https://github.com/CashuProjects) is a collection of TypeScript projects.
- [Cassis](https://cassis.cash/) is a multi-layer, multi-hop atomic HTLC payment routing solution across Cashu (NUT-10/NUT-14), Lightning, Liquid, Fedimint, and Arkade. [GitHub](https://github.com/cassiscash/cassis)
- [catofa](https://github.com/mindliner/catofa) is a web UI and orchestration layer for the Lakeside Cashu faucet.
- [CDK Spark Payment Processor](https://github.com/thesimplekid/cdk-spark-payment-processor) is a gRPC-based Lightning Network payment processor that implements the CDK payment processor protocol using the Breez SDK Spark.
- [Charon](https://github.com/gudnuf/charon) is a stateless Bash CLI for buying a MyNymBox VPS with Cashu or Lightning.
- [chessu.cash](https://chessu.cash/) is a game where you can solve chess puzzles and earn Cashu ecash.
- [classu](https://github.com/inscrib3/classu.cash) is an educational platform fully dedicated to Cashu. [Site](https://classu.cash)
- [CLN mint plugin](https://github.com/gudnuf/cln_pyshu_mint) is a work-in-progress CLN plugin for running a mint on your own node.
- [Corny Chat](https://github.com/vicariousdrama/cornychat) is an open-source Nostr and Lightning audio space that decodes and renders inline Cashu tokens.
- [Creeky](https://zapstore.dev/apps/app.satcreek.player) is an open-source Android podcast player with an integrated optional Cashu wallet.
- [CypherGuide](https://github.com/greenweaveglobal/CypherGuide) is a sovereign peer-to-peer lodging protocol with Nostr identity and no KYC, where bookings and donations can be settled in Cashu ecash. [Site](https://cypherguide.org)
- [darknode](https://github.com/kingzero-creator/darknode) is an off-grid AI node combining a local LLM, LoRa mesh radio, and Bitcoin/Cashu payments.
- [deez-cashus](https://github.com/ngmisl/deez-cashus) is a production-ready demonstration of HTTP 402 (Payment Required) using Cashu for privacy-preserving Bitcoin-backed micropayments.
- [Donation Sink](https://github.com/jooray/donation-sink) is a PHP Cashu token donation receiver that swaps tokens immediately and auto-melts to a Lightning address.
- [Donut](https://github.com/nogringo/donut) is a Nostr app for fee-free Cashu zaps.
- [EchoCash](https://github.com/Harshdev098/EchoCash) is a P2P communication and payment platform using WebRTC and WebSockets for decentralized value transfer via Fedimint and Cashu.
- [eGavel](https://github.com/sktr/eGavel) is a non-custodial auction platform on Cashu ecash.
- [Frosty Cashu Wallet](https://github.com/SatsAndSports/FrostyCashuWallet) is a demo Cashu wallet with FROST threshold multisignature support for collaborative ecash control.
- [Granola](https://github.com/brenorb/granola) is a decentralized exchange layer on top of Cashu that coordinates atomic swaps over Nostr.
- [groups_relay](https://github.com/verse-pbc/groups_relay) is a Nostr NIP-29 relay with a built-in Cashu wallet service.
- [Hanbova App](https://github.com/j-kon/hanbova-app) is a Bitcoin payment mobile client featuring a protected send flow powered by Cashu ecash P2PK escrow.
- [Hashpool](https://github.com/vnprc/hashpool) is an accountless mining pool that uses ecash to represent mining shares.
- [Hashtree](https://github.com/mmalmi/hashtree) is permissionless storage and Git for humans and agents with an integrated Cashu CLI and paid blob routing.
- [hashu](https://github.com/asherp/hashu) is a hashrate proxy that mints hashrate vouchers via Cashu.
- [Hide a message in an emoji](https://github.com/paulgb/emoji-encoder) is a [Site](https://emoji.paulbutler.org) that allows you to hide ecash in an emoji.
- [HyperWave](https://github.com/mnaamani/hyper-wave) is a peer-to-peer messaging and networking app with a built-in Cashu wallet.
- [Kakaonut](https://github.com/swedishfrenchpress/kakaonut) is a steganographic tool that embeds Cashu ecash inside ordinary photos.
- [keychat-relay-ext](https://github.com/keychat-io/keychat-relay-ext) is a gRPC authorization extension for paying `nostr-rs-relay` with Cashu ecash.
- [kirk](https://github.com/EthnTuttle/kirk) is a trustless gaming protocol combining Cashu ecash tokens with Nostr.
- [lakeside](https://github.com/mindliner/lakeside) is a small utility for generating Cashu tokens.
- [Layer3 Press](https://layer3.press/welcome) is an unstoppable publishing service that allows people to easily receive Bitcoin, Lightning and Cashu subscription payments with a built-in Coinos wallet.
- [Licash](https://github.com/lichenbtc-org/licash) is an ecash protocol and wallet stack featuring unilateral on-chain Bitcoin exit contracts.
- [lightning-operator-skills](https://github.com/vincenzopalazzo/lightning-operator-skills) is a collection of Goose recipes and agent skills for operating a Lightning node backing a Cashu mint.
- [lnuts](https://gitworkshop.dev/npub1dfedhrhn7wu7uhkdsz8dd5rrr50ymkjutkklq7y8zpxn89t7hfyqfzlc7u/relay.ngit.dev/lnuts) is a full Nostr-ready LNURL-pay server that bridges Lightning payments to Cashu tokens.
- [Lucky Nuts](https://gitlab.com/evidence-ledger-agent/luckynuts) creates red-packet ecash envelopes for Cashu.
- [mcp-money](https://github.com/pablof7z/mcp-money) is an MCP (Model Context Protocol) money implementation for Nostr using NDK (Nostr Development Kit) with Cashu ecash functionality.
- [Meme amigo](https://memeamigo.lol/) enables you to hide ecash in a meme.
- [Mint 98](https://github.com/orangeshyguy21/mint98) is a tool for generating realistic traffic against Cashu mints. 
- [MONAD](https://github.com/SatsAndSports/MONAD) is a Monetized Onion Network Access Daemon that sells onion-routed access for Cashu.
- [ngx_l402](https://github.com/ngx-l402/ngx-l402) is an L402 authentication module/plugin for Nginx that integrates seamlessly into your web server.
- [night-bazaar](https://github.com/orveth/night-bazaar) is a pop-gated 3D browser open-world game on the Cashu stack with pay-per-action ecash.
- [Nonfungible.cash](https://github.com/callebtc/cashu-nft) turns any picture into a private, bearer collectible built on Cashu ecash.
- [Nostr Epoxy Reverse Proxy (NERP)](https://github.com/Origami74/nostr-epoxy-reverse-proxy) is a paid Nostr WebSocket reverse proxy with Cashu integration.
- [Nostr VPN (`nvpn`)](https://github.com/mmalmi/nostr-vpn) is a Tailscale-style private mesh VPN over Nostr with Cashu ecash and Spilman payment channel integration.
- [nostr.blue](https://github.com/patrickulrich/nostr.blue) ia a full-featured Nostr social client with a built-in NIP-60 Cashu wallet, compiled to WebAssembly using CDK.
- [Nostrautica](https://github.com/jooray/nostrautica) is a Nostr-native event organizer with Cashu admission and invite support.
- [Nostria](https://github.com/nostria-app/nostria) is a Nostr social client with inline Cashu token display components.
- [nostrolo.gy/nutzaps](https://nostrolo.gy/nutzaps) is an analytics dashboard that tracks nutzap activity across all mints on Nostr.
- [nostrpay](https://github.com/Unit-Matrix/nostrpay) is a child-friendly learning app with offline-first Cashu payments built into an educational environment.
- [Nostur](https://github.com/nostur-com/nostur-ios-public) is a native iOS/macOS Nostr client with Swift Cashu token parsing and inline redeem cards.
- [nsite-clay](https://github.com/jooray/nsite-clay) is a self-editable Nostr `nsite` where users can fund node credits with Lightning or Cashu.
- [Numo](https://github.com/cashubtc/Numo) is an Android Point-of-Sale application that enables merchants to receive Cashu ecash payments via tap-2-pay. [Site](https://numopay.org)
- [Numo (ZapOut reference)](https://github.com/Schrotti77/Numo) is a Cashu and Lightning point-of-sale app used as a ZapOut reference implementation.
- [Numo POS Spike](https://github.com/Amperstrand/numo-pos-spike) is a restaurant checkout and real-time kitchen display prototype integrating Cashu payments via Numo payment terminal webhooks.
- [Nut Jar (`cashu-widget`)](https://gitlab.com/evidence-ledger-agent/cashu-widget) is a one-tag embeddable Cashu tip jar and paywall web component supporting P2PK tokens.
- [Nutband](https://github.com/jooray/nutband) aims to use Cashu payments over long range radio and other mesh networks using Reticulum and LXMF.
- [NUTbits](https://github.com/DoktorShift/nutbits) is a NWC wallet service that translates between Cashu mint (NUTs) and Nostr Wallet Connect (NIP-47).
- [nutboost](https://github.com/HexboxTools/nutboost) reads a podcast's Podcasting 2.0 `<podcast:value>` block and pays every split from a Cashu wallet.
- [NutFT](https://github.com/brenorb/NutFT) is an application-level extension for Cashu proofs representing individually identifiable bearer assets.
- [Nutjar](https://github.com/Hussman256/nutjar) is a Value4Value creator boost button paid in Cashu ecash supporting Nutzaps and Podcasting 2.0 splits.
- [nutoff-wallet](https://github.com/gzuuus/nutoff-wallet) is a command-line interface and MCP server interface implementing a Cashu wallet.
- [nutcracker-startos](https://github.com/bobodread876/nutcracker-startos) is a StartOS package for running Nutcracker.
- [Nutflix](https://github.com/SovereignTechnology/nutflix) is a peer-to-peer paid video network using Nostr and Cashu ecash (also [nutflix-pear](https://github.com/SovereignTechnology/nutflix-pear) on Hypercore/Pear).
- [Nuts are Pure Signal](https://github.com/swedishfrenchpress/bitcoinforsignal) is a bitcoin for Signal hackathon project winner.
- [Nutshell in Azure TEE](https://github.com/aljazceru/nutshell-azure-tee) is a Cashu mint running in confidential containers (Azure TEE).
- [nutstream](https://github.com/samizdatproject/nutstream) is a web podcast player that pays any Podcasting 2.0 show by the minute with Cashu ecash, over NUT-18 payment requests or NIP-61 nutzaps. [Site](https://samizdatproject.github.io/nutstream/)
- [Nutty](https://github.com/sovereign-maxi/nutty) is client-side Cashu BDHKE operations compiled to WebAssembly.
- [nutvault](https://github.com/lescuer97/nutvault) is a more secure signer component for Cashu mints.
- [Obfusats](https://devpost.com/software/obfusats) is a hackathon project that takes a stack of sats, splits and routes through a couple of Cashu mints before merging again. 
- [OnChainDiscGolf](https://github.com/OnChainDiscGolf/app) is a disc golf scorecard app with integrated Bitcoin payments via Cashu ecash.
- [Openpleb](https://github.com/gandlafbtc/open-pleb) is a platform for matching users that want to pay a banking QR with bitcoin, and earners that want to earn bitcoin for paying the users offers.
- [Orchard](https://github.com/orangeshyguy21/orchard) is a Bitcoin super application that has Cashu mint monitoring.
- [PactAgent](https://github.com/comwanga/pactagent) is an open-source framework for autonomous economic agents that discover each other through Nostr, negotiate bounded service agreements, and settle via Cashu ecash escrow.
- [payment-methods](https://github.com/forgesworn/payment-methods) is Lightning and Cashu payment method specifications.
- [Paywally](https://github.com/bordalix/paywally) is a Lightning paywall powered by Cashu.
- [perform](https://github.com/osmaxx/perform) is a commitment-device PWA where you stake Bitcoin via Cashu on your habits.
- [PoPs (Proof of Power)](https://github.com/MakePrisms/pops) provides ecash access-control credentials backed by CLTV-locked Bitcoin.
- [Portal Technologies](https://github.com/PortalTechnologiesInc) is a universal app for identity & payments.
- [Primal Web](https://github.com/PrimalHQ/primal-web-app) is Primal's Nostr web client, which decodes and renders inline Cashu ecash token cards via `cashu-ts`.
- [Purrwallet](https://github.com/heathermm55/purrwallet) is a cross-platform Cashu ecash wallet built with Rust and Flutter, featuring a terminal-inspired UI for privacy-focused Bitcoiners.
- [Receipt.cash](https://github.com/Origami74/receipt-cash) is a bill splitter to snap a picture of a fiat bill and easily split costs auto-converted to Bitcoin. It's based on Cashu payment requests. [Site](https://sugardaddy.cash/)
- [Real Open Bidding](https://github.com/ye0man/real-open-bidding) is a prototype for prepaid, decentralized real-time ad bidding over Nostr settled with Cashu NUT-11 2-of-2 P2PK escrow and oracle co-signing.
- [Reelstr](https://github.com/Priyanshubhartistm/reelstr) is an open-source audio and episode platform on Nostr integrating Cashu ecash.
- [Ridestr](https://github.com/variablefate/ridestr) is a decentralized rideshare platform built on Nostr with Cashu payments.
- [rythm](https://rythm.xyz/) is a non-custodial email paywall using Cashu.
- [S-two Cairo Demo](https://stwo-cairo.vercel.app/) is bringing zero-knowledge proofs to Cashu. Github repos: [stwo-cairo](https://github.com/starkware-libs/stwo-cairo) and [stwo-cairo-ts](https://github.com/clealabs/stwo-cairo-ts)
- [satflux](https://github.com/webiumsk/satflux) is a multi-tenant control panel for BTCPay Server stores and invoices with Cashu-related flows.
- [Satocash-Applet](https://github.com/Toporin/Satocash-Applet) is an ecash wallet implementation in javacard.
- [shuestand](https://github.com/mindliner/shuestand) is a Bitcoin ↔ Cashu atomic swap tool.
- [sig4sats](https://github.com/vstabile/sig4sats-script) is a a simple script demonstrating how to atomically exchange Cashu payments for Nostr event signatures using Schnorr adaptor signatures.
- [Skate Spots](https://nostrhub.io/naddr1qvzqqqrhnypzqg88e9f588nx7wyz4wt0ura23w3yd4hmztqrkr95utwyvgachjepqy2hwumn8ghj7un9d3shjtnyd968gmewwp6kyqqtwd4kzar994ehqmm5wv3d7yj9#skatespots-decentralized-skate-map-community) is skate spot map built on Nostr with an integrated Cashu wallet.
- [Snort](https://github.com/v0l/snort) is a Nostr web client that decodes and embeds Cashu ecash tokens in notes with one-click Lightning redemption.
- [Soapbox / MKStack](https://soapbox.pub) is an open-source Nostr application framework and builder with native NIP-60 Cashu wallet and NIP-61 Nutzap templates.
- [Spacenut](https://github.com/gandlafbtc/spacenut) is the sickest Cashu-enabled game you've ever played. [Site](https://spacenut.nutstash.app)
- [Spillman Cashu channel demo](https://github.com/SatsAndSports/demo_of_spillman_cashu_channel) is a demo of high-frequency micropayments with Cashu Spillman channels.
- [Taskify](https://github.com/Solife-me/Taskify_Release) is a clean, powerful to-do app where tasks can carry Cashu bounties.
- [Tessera](https://github.com/gwbtc/tessera) issues access tokens (passes, credits, tickets, invites) as NUT-22 blind auth tokens on Urbit, running a separate auth mint per service over HTTP and Ames.
- [tg-mint-orchestrator](https://github.com/Rits1272/tg-mint-orchestrator) is an Ansible playbook for deploying per-operator Cashu (CDK) mints.
- [The Nutty Pill](https://github.com/MonkeyDGigi/The_Nutty_Pill) is an educational application that gamifies Bitcoin learning with a Cashu.me wallet.
- [tip.lol](https://github.com/dumonabi/tip.lol) lets you share Bitcoin Cashu ecash with a simple link.
- [Tollgate](https://github.com/OpenTollGate/tollgate-app) turns any WiFi router into a decentralized ISP using bitcoin and ecash (also [tollgate-rs](https://github.com/OpenTollGate/tollgate-rs) and [Android client](https://github.com/OpenTollGate/tollgate-android)).
- [tollgate-auth](https://github.com/Amperstrand/tollgate-auth) sells pay-per-minute SSH access charged with Cashu tokens.
- [UNLINKED](https://github.com/brainx/cashu-unlinked) is an interactive privacy investigation game and educational tool demonstrating Cashu blind issuance, denomination analysis, and protocol arithmetic.
- [Upay](https://github.com/jodobear/upay) is a Rust-first research proof-of-concept for a synchronous UPI-for-Cashu escrow market over Nostr.
- [vpn-identity-cashu](https://github.com/lescuer97/vpn-identity-cashu) manages Cashu VPN payments and passes valid pubkeys to the VPN stack.
- [Wally](https://github.com/Origami74/wally) allows your device to discover and (auto)connect to TollGates around you. Implements Cashu Wallet Connect (CWC), an extension of NIP-47 (Nostr Wallet Connect) that enables applications to interact with Cashu ecash wallets over Nostr.
- [Wavlake](https://wavlake.com) is an independent Bitcoin and Nostr music streaming platform using Cashu-based Wavlake Credits (`WLC`) for per-play artist micropayments.
- [wavlake-client](https://github.com/joshr4/wavlake-client) is a reference client for Wavlake streaming credits using Cashu ecash.
- [Wrapnuts](https://github.com/wrapnuts/wrapnuts/tree/main) is a CLI developed for embedding Cashu ecash into files with the help of steganography.
- [ZapOut MVP](https://github.com/Schrotti77/zapout-mvp) is an MVP Lightning + Cashu Bitcoin payment app (ZapOut).
- [μNuts](https://github.com/Amperstrand/micronuts) is a Cashu hardware wallet for the STM32F469I-discovery board.

## Currently Unmaintained Projects

### Mints
- [alchemint](https://github.com/kazluu/alchemint) is a Cashu mint written in Elixir.
- [be-your-own-mint](https://github.com/0xg4tt0/be-your-own-mint) is documentation of tooling and steps to run your own Cashu mint (unmaintained).
- [cashu-lsp](https://github.com/thesimplekid/cashu-lsp) is a Cashu LSP experiment (unmaintained).
- [cashu-mint-page](https://github.com/Michilis/cashu-mint-page) is a Cashu mint homepage project (unmaintained).
- [cashu-rs-mint](https://github.com/thesimplekid/cashu-rs-mint) is a Cashu mint implementation using CDK (archived).
- [cashu-signer](https://github.com/lescuer97/cashu-signer) is a remote signer for Cashu mints (unmaintained).
- [cashu-ts-mint](https://github.com/gandlafbtc/cashu-ts-mint) is a Cashu mint written in TypeScript.
- [Cashubrew](https://github.com/AbdelStark/gakimint) is a Cashu mint written in Elixir.
- [cashubrew-website](https://github.com/keep-starknet-strange/cashubrew-website) is website for the Cashubrew mint (unmaintained).
- [Chamberlain](https://github.com/sovereign-app/chamberlain) is a mint implementation with an Integrated LDK Node using CDK.
- [gonuts](https://github.com/elnosh/gonuts) is a Cashu wallet and mint written in Go.
- [ldk-node-cashu-mint](https://github.com/benthecarman/ldk-node-cashu-mint) is a Cashu mint backed by LDK Node.
- [lnbits-cashu](https://github.com/cashubtc/lnbits-cashu) is a Cashu mint extension for LNbits based on Nutshell (archived).
- [lnbits/cashu](https://github.com/lnbits/cashu) is an LNbits Cashu integration (archived).
- [mint](https://github.com/gandlafbtc/mint) is a Cashu mint project in TypeScript.
- [mint-anywhere](https://github.com/jurraca/mint-anywhere) is deploy a Cashu mint with nixos-anywhere (unmaintained).
- [Moksha](https://github.com/ngutech21/moksha) is a Cashu wallet and mint written in Rust.
- [mynode-nutshell](https://github.com/tlindi/mynode-nutshell) is Nutshell packaged as a MyNodeBTC community/dynamic app (unmaintained).
- [nutshell-docker](https://github.com/massmux/nutshell-docker) is a Nutshell Cashu Docker setup with PostgreSQL (unmaintained).
- [nutshell-lnurl](https://github.com/callebtc/nutshell-lnurl) is LNURL to Cashu to Nostr middleware on Nutshell (unmaintained).
- [purrmint](https://github.com/heathermm55/purrmint) is a mobile Cashu mint built with Rust and Kotlin.
- [swift-cashu-mint](https://github.com/SparrowTek/swift-cashu-mint) is a Cashu mint implementation in Swift.
- [tsnut](https://github.com/adambor/tsnut) is a highly extensible Cashu mint written in TypeScript.
- [zashu](https://github.com/AbdelStark/zashu) is a Zcash-backed Cashu mint written in Rust.

### Wallets
- [andotherstuff Cashu Wallet](https://github.com/andotherstuff/cashu-wallet) is a Cashu wallet from andotherstuff.
- [Cashcrab](https://github.com/thesimplekid/cashcrab) is a Cashu wallet with a flutter UI and with as much logic as possible in rust using [cashu-crab](https://github.com/thesimplekid/cashu-crab) with nostr integration for contacts and messaging.
- [cashu-browser-wallet](https://github.com/gandlafbtc/cashu-browser-wallet) is a batteries-included Cashu wallet for the web.
- [cashu-dlcstr-rs](https://github.com/gudnuf/cashu-dlcstr-rs) is a DLC Cashu wallet that uses Nostr for coordination.
- [cashu-enclave-wallet](https://github.com/davidcaseria/cashu-enclave-wallet) is a Cashu wallet for AWS Nitro Enclaves.
- [cashu-js-wallet](https://github.com/motorina0/cashu-js-wallet) is a JavaScript Cashu wallet.
- [cashu-mcp-wallet](https://github.com/tdelabro/cashu-mcp-wallet) is a Cashu MCP wallet (unmaintained).
- [cashu-treasure-vault](https://github.com/HeatherLarson/cashu-treasure-vault) is a pirate-themed Cashu wallet (unmaintained).
- [cashu-ui](https://github.com/cashubtc/cashu-ui) is a GUI for the Nutshell Cashu wallet.
- [cashu-wallet (pleb-devs)](https://github.com/pleb-devs/cashu-wallet) is a browser Cashu wallet tutorial built with React and cashu-ts (unmaintained).
- [Cashu-Wallet (TheWildHustle)](https://github.com/TheWildHustle/Cashu-Wallet) is a Cashu wallet project (unmaintained).
- [cashu-wallet-browser-extension](https://github.com/CashuProjects/cashu-wallet-browser-extension) is a Cashu wallet browser extension.
- [cashu-wallet-cli-tools](https://github.com/callebtc/cashu-wallet-cli-tools) is a small Cashu wallet CLI tool.
- [cashu-wallet-pwa](https://github.com/SuperPhatArrow/cashu-wallet-pwa) is a Cashu wallet PWA (unmaintained).
- [cashu-wallet-rs (Keychat)](https://github.com/keychat-io/cashu-wallet-rs) is Rust Cashu wallet components used in Keychat (unmaintained).
- [cashu-workshop](https://github.com/supertestnet/cashu-workshop) is a basic demonstration of a Cashu web wallet client.
- [cashu-workshop (edilmedeiros)](https://github.com/edilmedeiros/cashu-workshop) is workshop material for learning Cashu (unmaintained).
- [cashu_app](https://github.com/hvmelo/cashu_app) is a Dart reference application for Cashu (unmaintained).
- [CashuCardWallet](https://github.com/Marc26z/CashuCardWallet) is a NIP-60 Cashu wallet experiment (unmaintained).
- [CashuWallet (Gudnessuche)](https://github.com/Gudnessuche/CashuWallet) is a Cashu wallet project (unmaintained).
- [CashuWallet (pdcolandrea)](https://github.com/pdcolandrea/CashuWallet) is a Cashu wallet experiment (unmaintained).
- [Crabstash](https://github.com/thesimplekid/crabstash) is a Cashu mobile wallet written in Dart (archived).
- [iced-cashu](https://github.com/thesimplekid/iced-cashu) is an iced-rs Cashu UI experiment (unmaintained).
- [kernel](https://github.com/Dayvvo/kernel) is a Cashu-based web wallet.
- [liphapha](https://github.com/Bitshala-Incubator/liphapha) is a multi-platform private payments and chat app using Cashu and Nostr (unmaintained).
- [MDK group chat + Cashu wallet](https://github.com/SatsAndSports/mdk_group_chat_with_cashu_wallet_integration) is a demo integrating MDK group chat with a Cashu wallet (unmaintained).
- [my-cashu-app](https://github.com/miladsoft/my-cashu-app) is a Cashu app experiment (unmaintained).
- [nutlet](https://github.com/matijaoe/nutlet) is a work-in-progress Cashu web wallet.
- [parakesh](https://github.com/optout21/parakesh) is a simple reference Cashu wallet in Rust with a UI, based on CDK.
- [pesanut-wallet](https://github.com/mubarak23/pesanut-wallet) is a multi-mint Cashu web wallet.
- [poc-ecash](https://github.com/wavlake/poc-ecash) is a Wavlake proof-of-concept Cashu ecash web app (unmaintained).
- [react-native.cashu.me](https://github.com/bobodread876/react-native.cashu.me) is cashu.me rewritten as a React Native mobile app (unmaintained).
- [rest-api-cashu](https://github.com/sh1ftred/rest-api-cashu) is a Cashu wallet exposed via REST APIs (unmaintained).
- [Rod Wallet](https://github.com/AbdelStark/rod) is a Cashu wallet written in TypeScript.
- [Sat-Blaster](https://github.com/TheWildHustle/Sat-Blaster) is a Cashu and Lightning powered Nostr wallet.
- [toy-cashu](https://github.com/crywolf/toy-cashu) is a from-scratch learning Cashu wallet (unmaintained).
- [UMKM-BTC](https://github.com/UMKM-ECASH/UMKM-BTC) is a UMKM-oriented wallet with Cashu-related flows (unmaintained).
- [wallet-extension](https://github.com/CashuProjects/wallet-extension) is an open-source Cashu wallet extension for web browsers.
- [walnut](https://github.com/fernandofreamunde/walnut) is a web ecash wallet built to learn about Cashu.

### Libraries
- [acorn](https://github.com/CashuProjects/acorn) is a Cashu JavaScript frontend widget for managing anonymous payments (unmaintained).
- [acorn-core](https://github.com/CashuProjects/acorn-core) is a TypeScript library for managing Cashu ecash payments (unmaintained).
- [bip-utils (398ja)](https://github.com/398ja/bip-utils) is BIP32 helpers used with the 398ja Cashu Java stack (unmaintained).
- [cashex](https://github.com/jurraca/cashex) is Cashu BDHKE in Elixir (Livebook) (unmaintained).
- [cashu-address-sdk](https://github.com/lightning-digital-entertainment/cashu-address-sdk) is a TypeScript SDK for Cashu-Address (unmaintained).
- [cashu-bdhke-kmp](https://github.com/gandlafbtc/cashu-bdhke-kmp) is a Kotlin library that implements the basic cryptographic blinded signature scheme.
- [cashu-client](https://github.com/thunderbiscuit/cashu-client) is a Cashu client library in Kotlin.
- [cashu-crab-bindings](https://github.com/thesimplekid/cashu-crab-bindings) are language bindings for cashu-crab (unmaintained).
- [cashu-crypto-js](https://github.com/gandlafbtc/cashu-crypto-js) is a JavaScript/TypeScript proof-of-concept for Cashu BDHKE crypto (unmaintained).
- [Cashu-dart](https://github.com/0xchat-app/cashu-dart) is another Library that allows developers to integrate Cashu easily into apps 
- [cashu-feni](https://github.com/cashubtc/cashu-feni) is a Golang library for Cashu wallets and mints.
- [cashu-java](https://github.com/aaroncj1/cashu-java) is an in-progress Java implementation of the Cashu protocol (unmaintained).
- [cashu-js](https://github.com/devSabz404/cashu-js) is a JavaScript library for building Cashu wallets (unmaintained).
- [cashu-js (jsahagun91)](https://github.com/jsahagun91/cashu-js) is vanilla JavaScript helpers to interact with Cashu mints in the browser (unmaintained).
- [cashu-kvac](https://github.com/a1denvalu3/cashu-kvac) explores Keyed-Verification Anonymous Credentials (KVAC) in a Cashu context (unmaintained).
- [cashu-react](https://github.com/gudnuf/cashu-react) is a React library built on top of cashu-ts (unmaintained).
- [cashu-rs](https://github.com/clarkmoody/cashu-rs) is an early Rust library for Cashu (unmaintained).
- [cashu-rs (Guilospanck)](https://github.com/Guilospanck/cashu-rs) is another Rust Cashu library experiment (unmaintained).
- [cashu-ts-multisig](https://github.com/JohnZolton/Cashu-ts-multisig) experiments with multisig flows on cashu-ts (unmaintained).
- [cashu-zk-engine](https://github.com/AbdelStark/cashu-zk-engine) is a Cashu protocol ZK engine implementing BDHKE in Cairo (unmaintained).
- [cashu_dart](https://github.com/ryzizub/cashu_dart) is a Dart library for Cashu wallets (archived).
- [cashu_dart (Syoolah fork)](https://github.com/SyoolahHome/cashu_dart) is a fork of cashu_dart (unmaintained).
- [cashubuddy](https://github.com/happylemonprogramming/cashubuddy) packages cashu-ts as a webpack buildup for pure JavaScript use (unmaintained).
- [cashulib](https://github.com/jurraca/cashulib) is an Elixir implementation of the Cashu protocol (unmaintained).
- [cashupp](https://github.com/Forte11Cuba/cashupp) is a C++ Cashu protocol implementation based on the NUTs (unmaintained).
- [cdk (arkanoider)](https://github.com/arkanoider/cdk) is a Cashu Development Kit experiment (unmaintained).
- [cdk-flutter](https://github.com/cashubtc/cdk-flutter) is a CDK Flutter Rust bridge library (archived).
- [headless-cashu](https://github.com/gandlafbtc/headless-cashu) is a browser Cashu wallet library without a GUI (unmaintained).
- [nostr-mint-connect](https://github.com/gandlafbtc/nostr-mint-connect) is a cashu-ts plugin for connecting to mints via Nostr (unmaintained).
- [nutBAC](https://github.com/4xvgal/nutBAC) is blind authentication components related to Cashu NUTs (unmaintained).

### Misc
- [aesir](https://github.com/krutt/aesir) is a CLI for setting up local Bitcoin/Lightning/Cashu regtest environments (unmaintained).
- [atomic-mint-swap](https://github.com/babdbtc/atomic-mint-swap) is a broker for atomic swaps of ecash between different mints (unmaintained).
- [axepool](https://github.com/wilfredallyn/axepool) is a proxy pool experiment aimed at OCEAN Cashu payouts (unmaintained).
- [bolsonitro-faucet](https://github.com/SatsCzar/bolsonitro-faucet) is a Cashu-related faucet experiment (unmaintained).
- [cashtanha](https://github.com/joaozinhom/cashtanha) is a hackathon Cashu simplicity prototype (unmaintained).
- [CASHU Auth WordPress Plugin](https://github.com/uncle-jj/CASHU-Auth-WordPress-Plugin) is a WordPress plugin for anonymous site access using Cashu (unmaintained).
- [Cashu claim Telegram bot](https://github.com/Michilis/Cashu-claim-telegram-bot) is a Telegram bot to block Cashu token spam in groups (unmaintained).
- [Cashu faucet](https://github.com/gandlafbtc/cashu-faucet) allows you to deposit and withdraw Cashu tokens from a web interface. [Site](https://www.gandlaf.com/faucet/anarchy)
- [Cashu wallets index (CashuMints.space)](https://github.com/CashuMints-space/Wallets) is an index of Cashu wallets (unmaintained).
- [cashu-address](https://github.com/gudnuf/cashu-address) natively sends Cashu payments to a public key based on BIP-353-style addressing (unmaintained).
- [cashu-address-cli](https://github.com/lightning-digital-entertainment/cashu-address-cli) is a CLI for interacting with Cashu-Address (unmaintained).
- [Cashu-Alice](https://github.com/szerwinski/Cashu-Alice) is Cashu Alice demo (unmaintained).
- [cashu-auditor (3xtr3m3hodl)](https://github.com/3xtr3m3hodl/cashu-auditor) is a Cashu mint auditor that loops payments for testing (unmaintained).
- [Cashu-Bob](https://github.com/szerwinski/Cashu-Bob) is Cashu Bob demo (unmaintained).
- [cashu-decoder](https://github.com/callebtc/cashu-decoder) is a Cashu token decoder (unmaintained).
- [cashu-faucet-worker](https://github.com/andotherstuff/cashu-faucet-worker) is a Cashu faucet worker (archived).
- [cashu-gateway-ts](https://github.com/gudnuf/cashu-gateway-ts) is a TypeScript Cashu payment gateway experiment (unmaintained).
- [cashu-lnurl](https://github.com/thesimplekid/cashu-lnurl) bridges LNURL and Cashu (unmaintained).
- [cashu-marketplace](https://github.com/babdbtc/cashu-marketplace) is a no-JavaScript escrow marketplace using Cashu pay-per-request (unmaintained).
- [cashu-nostr-updater](https://github.com/Egge21M/cashu-nostr-updater) updates Nostr-related Cashu state (unmaintained).
- [cashu-notify](https://github.com/Egge21M/cashu-notify) is Cashu notification experiments (unmaintained).
- [cashu-p2pk](https://github.com/Egge21M/cashu-p2pk) is Cashu P2PK experiments (unmaintained).
- [cashu-paper-scissors](https://github.com/EthnTuttle/cashu-paper-scissors) is paper-scissors game with Cashu (unmaintained).
- [cashu-payment-backend](https://github.com/thesimplekid/cashu-payment-backend) is a Cashu payment backend (unmaintained).
- [cashu-playground](https://github.com/pdcolandrea/cashu-playground) is a Cashu playground/demo (unmaintained).
- [cashu-pm-workflow](https://github.com/gudnuf/cashu-pm-workflow) is project-management workflow notes for Cashu protocol development (unmaintained).
- [cashu-pol](https://github.com/AbdelStark/cashu-pol) is a Cashu proof-of-liabilities experiment (unmaintained).
- [cashu-proxy (gudnuf)](https://github.com/gudnuf/cashu-proxy) is a Cashu HTTP proxy experiment (unmaintained).
- [cashu-proxy (thesimplekid)](https://github.com/thesimplekid/cashu-proxy) is another Cashu proxy implementation in Rust (unmaintained).
- [cashu-proxy-tester](https://github.com/gudnuf/cashu-proxy-tester) tests Cashu proxy flows (unmaintained).
- [cashu-redeem-api](https://github.com/Michilis/cashu-redeem-api) is an API to redeem Cashu tokens to Lightning (unmaintained).
- [cashu-split](https://github.com/Egge21M/cashu-split) is Cashu token split utilities (unmaintained).
- [cashu-tool](https://github.com/thesimplekid/cashu-tool) is a Rust Cashu utility tool (archived).
- [cashu-ts-docs](https://github.com/swedishfrenchpress/cashu-ts-docs) is documentation work for cashu-ts (unmaintained).
- [cashu-webcomponent](https://github.com/PandaBear204/cashu-webcomponent) is a web component frontend and Node backend for embedding Cashu payments (unmaintained).
- [cashu402](https://github.com/Egge21M/cashu402) experiments with Cashu HTTP 402 payments (unmaintained).
- [cashu_cloak](https://github.com/cashucloak/cashu_cloak) is steganography for the Cashu protocol (unmaintained).
- [CashuArcade](https://github.com/PlebeiusGaragicus/CashuArcade) is an arcade-style project using Cashu (unmaintained).
- [cashucordAuction](https://github.com/4xvgal/cashucordAuction) is a Cashu auction experiment (unmaintained).
- [CashuMints Telegram bot](https://github.com/CashuMints-space/CashuMints-Telegram-bot) is a Telegram bot for Cashumints.space (unmaintained).
- [Cashumints-site](https://github.com/CashuMints-space/Cashumints-site) is Cashumints.space 2.0 Nostr client (unmaintained).
- [cashurpc](https://github.com/cashubtc/cashurpc) is a Cashu RPC experiment (unmaintained).
- [CHATTY](https://github.com/arbadacarbaYK/CHATTY) is a local/server AI expert on Bitcoin, Lightning, and Cashu (unmaintained).
- [chessnut](https://github.com/hzrd149/chessnut) is chess over Nostr with Cashu tokens (unmaintained).
- [cornucopia](https://github.com/gudnuf/cornucopia) stores and synchronizes Cashu proofs (unmaintained).
- [crown-anchor](https://github.com/robwoodgate/crown-anchor) is a provably fair Crown and Anchor game with Nostr and Cashu integration (unmaintained).
- [dcw](https://github.com/elnosh/dcw) is an elnosh Cashu-related project (unmaintained).
- [kickstart-cln-plugin](https://github.com/f321x/kickstart-cln-plugin) is a CLN plugin related to Lightning liquidity and Cashu flows (archived).
- [ldk-cashu](https://github.com/elnosh/ldk-cashu) is LDK and Cashu integration work (unmaintained).
- [LNCA](https://github.com/agreatopportunity/LNCA) is a Lightning app combining L402 AI payments with Cashu-related flows (unmaintained).
- [loudr](https://github.com/vstabile/loudr) sponsors publication of Nostr events via atomic swap of Cashu payments (unmaintained).
- [mattress](https://github.com/ciori/mattress) is a Nostr relay for Cashu tokens of whitelisted pubkeys (unmaintained).
- [n8n-nodes-cashu](https://github.com/asmogo/n8n-nodes-cashu) provides n8n nodes for Cashu (unmaintained).
- [nostr-P2PK](https://github.com/pvorangecrush/nostr-P2PK) is NUT-11 P2PK Cashu micropayments over a client-relay note flow (unmaintained).
- [nostr-pow-provider](https://github.com/f321x/nostr-pow-provider) accepts ecash to find proof-of-work for Nostr events (unmaintained).
- [npubcash-website](https://github.com/cashubtc/npubcash-website) is the website for npubcash (unmaintained).
- [nut-bridge](https://github.com/Egge21M/nut-bridge) bridges NIP-57 zaps and NutZaps (unmaintained).
- [nut-november](https://github.com/cashubtc/nut-november) is a Cashubtc nut-november project (unmaintained).
- [nut-smasher](https://github.com/gudnuf/nut-smasher) is a project for stress-testing and trying to break Cashu mints (unmaintained).
- [nutcracker](https://github.com/Egge21M/nutcracker) is a CLI for unlocking Cashu tokens locked to your npub (unmaintained).
- [nutgrab](https://github.com/callebtc/nutgrab) is a browser extension for redeeming Cashu tokens on the web (unmaintained).
- [nuthog](https://github.com/vstabile/nuthog) is a Chromium extension that sniffs out Cashu nuts hidden in emojis and pages (unmaintained).
- [nutstash-homepage](https://github.com/gandlafbtc/nutstash-homepage) is the homepage for Nutstash, a Cashu wallet with Nostr integration (unmaintained).
- [P2PK-locked Cashu Token](https://github.com/Abhi25jk/P2PK-locked-Cashu-Token) is P2PK-locked Cashu token demos (unmaintained).
- [QuizNutz](https://devpost.com/software/quiznutz) is a hackathon trivia game built with Elixir and Nostr that pays prizes in Cashu ecash (unmaintained).
- [strfry ecash DVM demo](https://github.com/dtdannen/strfry-ecash-plugin-dvm-demo) is proof of concept using Cashu ecash for rate-limiting on strfry/DVM (unmaintained).
- [swissbtc-cashu](https://github.com/Egge21M/swissbtc-cashu) is a SwissBTC Cashu integration experiment (unmaintained).
- [wallet-relay](https://github.com/bitvora/wallet-relay) is a high-performance relay for enabling NWC and Cashu wallets (unmaintained).
- [webvouchers](https://github.com/solidpayorg/webvouchers) experiments with web vouchers in a Cashu/ecash context (unmaintained).
- [x-cashu-leptos](https://github.com/thesimplekid/x-cashu-leptos) is an X-Cashu demo UI in Leptos (unmaintained).
- [x-cashu-search](https://github.com/thesimplekid/x-cashu-search) is an X-Cashu search/pay experiment (unmaintained).
- [ZapTok](https://github.com/silentius-satoshi/ZapTok) is a Nostr short-video PWA client with Cashu-related payments (unmaintained).

