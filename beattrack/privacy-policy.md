# Política de privacidade — BeatTrack

*Versão 1.6 · 29/11/2026 · English version below.*

Última atualização: 29 de novembro de 2026

## Português (Brasil)

**Quem somos.** BeatTrack é um player de música independente, que ajusta o BPM das músicas e separa os elementos delas (voz, bateria, baixo e outros). Ele é publicado por Clayton K. N. Passos ("nós"), pessoa física no Brasil. Para a LGPD (Lei 13.709/2018) e o GDPR (Regulamento UE 2016/679), somos o controlador dos tratamentos descritos aqui. Contato, inclusive para exercer seus direitos: o e-mail informado na página do app na Google Play.

Como agente de tratamento de pequeno porte (Resolução CD/ANPD nº 2/2022), não nomeamos encarregado (DPO); o canal acima cumpre esse papel.

**Resumo.** O app funciona sem conta, sem login e sem servidor nosso. Nós não recebemos nenhum dado seu. Suas músicas nunca saem do aparelho. O app é grátis e se mantém com anúncios do Google AdMob. O app é indicado para maiores de 13 anos.

**Suas músicas.** O app lê os arquivos de áudio do aparelho (permissão `READ_MEDIA_AUDIO`; `READ_EXTERNAL_STORAGE` até o Android 12) para listar, tocar, medir o BPM e separar os elementos. Tudo isso roda **no próprio aparelho**: nenhum áudio é enviado para nós nem para ninguém.

**O que o app guarda no aparelho.** Ficam **só no seu aparelho**, até você apagar os dados do app ou desinstalá-lo:
- o modo de ordenação da lista e a sua ordem manual;
- os elementos separados das músicas que você mandou separar: no armazenamento do app (as 3 últimas) ou na pasta que você escolher em Configurações. Você os apaga com "Limpar elementos";
- a estrutura (BPM, tempos, seções e frases) das músicas que você mandou analisar, para abrir na hora nas próximas vezes. Você a apaga com "Apagar análise";
- as estruturas que você descreve à mão em "Estrutura manual" (título, artista, gênero, BPM e seções, no formato do emusicality). Você as apaga com "Apagar estrutura manual";
- o modelo de separação, que já vem com o app (em instalações sem ele, só depois que você pede o download).

Nada disso identifica você nem é enviado para nós.

**Backup na sua conta Google.** Se o backup do Android estiver ligado no aparelho, o próprio Android copia para a sua conta Google **só as estruturas das músicas (seções e frases) e a ordem da lista**, e as devolve quando você reinstala o app ou troca de aparelho. O backup é do Google, criptografado, e nós não temos acesso a ele; você o desliga nas configurações do Android (<https://support.google.com/android/answer/2819582>).

**Internet.** O app usa a internet só para:
- **os anúncios** (veja abaixo);
- **baixar o modelo de separação**, cerca de 300 MB, só em instalações que não o trazem embutido e só quando você pede. O download vem do GitHub (<https://github.com/netstart/music-beat-android/releases>), que, como qualquer site, recebe o endereço IP do aparelho e o trata conforme a política dele (<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>).
- **consultar o catálogo de estruturas**, ao abrir uma música que ainda não tem estrutura no aparelho: o app baixa do GitHub a lista pública de estruturas (<https://github.com/netstart/music-beat-android/tree/main/structures>), no máximo uma vez por dia, e, se a música estiver nela, o arquivo da estrutura dela. Nada do aparelho é enviado; como qualquer site, o GitHub recebe o endereço IP e, no segundo caso, sabe qual arquivo do catálogo foi baixado.
- **enviar uma estrutura manual para o GitHub**, só quando você toca em "Enviar para o GitHub": o app abre o navegador numa issue **pública** do repositório do app, já preenchida com a estrutura (título, artista e seções). Nada é enviado se você não publicar; publicando, ela fica visível para qualquer pessoa, com a sua conta do GitHub, e o GitHub a trata conforme a política dele (<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>).

**Anúncios.** O app mostra um banner do Google AdMob no fim da tela principal, depois do conteúdo. Não há anúncio de tela cheia nem anúncio que interrompa a música.

O SDK do Google Mobile Ads, operado pelo Google, pode coletar e compartilhar com o Google, de forma criptografada (TLS):
- o endereço IP (para estimar a região);
- o ID de publicidade do aparelho;
- informações do aparelho;
- interações com os anúncios (exibições e toques);
- dados de diagnóstico.

O Google usa esses dados para mostrar e medir os anúncios e evitar fraude. Para esses dados, o Google atua como controlador independente; nós não recebemos nem guardamos esses dados. Os anúncios personalizados usam perfis automatizados do Google, que não produzem nenhuma decisão com efeito jurídico sobre você.

Onde a lei exige (por exemplo, no Espaço Econômico Europeu, no Reino Unido, na Suíça e em alguns estados dos EUA), o app mostra o formulário de consentimento do Google (UMP) antes de pedir anúncios, com a opção de não consentir. Se você recusar, verá só anúncios não personalizados. Você pode rever a escolha a qualquer momento no menu › Privacidade dos anúncios, e redefinir ou excluir o ID de publicidade nas configurações do Android. Como o Google usa esses dados: <https://policies.google.com/privacy> e <https://policies.google.com/technologies/partner-sites>.

**Bases legais.**
- **Download do modelo:** execução do recurso que você pediu (LGPD art. 7º, V; GDPR art. 6(1)(b)).
- **Anúncios personalizados e acesso a identificadores do aparelho, onde a lei exige:** seu consentimento (LGPD art. 7º, I; GDPR art. 6(1)(a) e art. 5(3) da Diretiva ePrivacy), que pode ser retirado a qualquer momento pelo menu › Privacidade dos anúncios, sem afetar o que já foi feito antes.
- **Anúncios não personalizados, medição e prevenção de fraude:** legítimo interesse em manter o app gratuito e seguro (LGPD art. 7º, IX; GDPR art. 6(1)(f)), ou consentimento onde a lei o exigir.

**Transferência internacional.** O Google e o GitHub podem tratar dados em servidores fora do seu país, inclusive nos EUA. O Google adota cláusulas contratuais padrão e o EU-U.S. Data Privacy Framework (<https://business.safety.google/adsprocessorterms/>), salvaguardas aceitas pela LGPD (art. 33) e pelo GDPR (capítulo V).

**Retenção.** O que fica no aparelho permanece até você limpar os dados do app ou desinstalá-lo. Os dados de anúncio ficam com o Google pelos prazos da política dele (<https://policies.google.com/technologies/retention>).

**Segurança.** Não temos servidor nem banco de dados com informações suas. Toda comunicação do app com o Google e o GitHub é criptografada (HTTPS/TLS).

**O que o app NÃO coleta.** Nós não coletamos nome, e-mail, contatos, localização precisa, fotos, microfone, câmera nem dados sensíveis. Não há compras dentro do app.

As permissões do Android são:
- leitura de áudio (`READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`);
- internet e estado da rede (anúncios, download do modelo e catálogo de estruturas);
- ID de publicidade (`AD_ID`, usado pelo SDK do Google Mobile Ads).

**Crianças e adolescentes.** O app é para maiores de 13 anos, não é direcionado a crianças e não faz parte do programa Famílias da Google Play. Não coletamos dados de ninguém, inclusive de menores de 13 anos (COPPA, nos EUA). Se você está abaixo da idade de consentimento digital do seu país (entre 13 e 16 anos na União Europeia), peça a um responsável para fazer a escolha do formulário de anúncios, ou escolha não consentir. Para adolescentes no Brasil, o tratamento segue o melhor interesse deles (LGPD art. 14).

**Seus direitos.** Pela LGPD (art. 18) você pode pedir: confirmação de que há tratamento, acesso, correção, anonimização, bloqueio ou eliminação, portabilidade, informação sobre com quem os dados são compartilhados, informação sobre a possibilidade de não consentir e as consequências disso, revogação do consentimento e oposição. Pelo GDPR (arts. 15 a 22) você tem direitos equivalentes: acesso, retificação, apagamento, limitação, portabilidade, oposição e retirada do consentimento.

Como nós não guardamos dados pessoais seus, a maioria desses direitos se exerce direto nos controles abaixo:
- **O que o app guardou:** limpe os dados do app ou desinstale-o nas configurações do Android.
- **Consentimento de anúncios:** menu › Privacidade dos anúncios.
- **ID de publicidade:** configurações do Android › Privacidade › Anúncios (redefinir ou excluir).
- **Dados com o Google:** <https://myadcenter.google.com> e <https://myaccount.google.com>.

Se preferir, escreva para o contato da página da loja: respondemos em até 15 dias (LGPD art. 19) ou um mês (GDPR art. 12). Você também pode reclamar à ANPD (<https://www.gov.br/anpd>) ou à autoridade de proteção de dados do seu país (no Espaço Econômico Europeu: <https://edpb.europa.eu/about-edpb/about-edpb/members_en>; no Reino Unido: <https://ico.org.uk>).

**Residentes nos EUA (Califórnia e outros estados).** Nos últimos 12 meses, as únicas categorias de dados pessoais envolvidas foram identificadores (ID de publicidade, IP), atividade de internet (interações com anúncios) e geolocalização aproximada, recebidas pelo Google pelo SDK de anúncios. Nós não vendemos dados por dinheiro, mas o uso desses identificadores para publicidade comportamental pode ser considerado "venda" ou "compartilhamento" pela CCPA/CPRA e leis semelhantes. Para recusar, use o menu › Privacidade dos anúncios ("Don't sell or share my data") ou exclua o ID de publicidade. Não coletamos dados sensíveis e não tratamos de forma diferente quem exerce esses direitos.

**Mudanças.** Mudanças nesta política são publicadas neste endereço, com nova data e versão. Se uma mudança exigir novo consentimento, o app vai pedi-lo.

## English

**Who we are.** BeatTrack is an independent music player that changes a song's BPM and separates its parts (vocals, drums, bass and other). It is published by Clayton K. N. Passos ("we"), an individual in Brazil. Under the GDPR (EU Regulation 2016/679) and Brazil's LGPD (Law 13,709/2018), we are the controller of the processing described here. Contact, including to exercise your rights: the e-mail shown on the app's Google Play page.

As a small-scale processing agent (ANPD Resolution 2/2022), we have not appointed a data protection officer; the contact above serves that role.

**Summary.** The app works with no account, no login and no server of ours. We receive none of your data. Your music never leaves your device. The app is free and is funded by Google AdMob ads. The app is meant for ages 13 and up.

**Your music.** The app reads the audio files on your device (permission `READ_MEDIA_AUDIO`; `READ_EXTERNAL_STORAGE` up to Android 12) to list, play, measure the BPM and separate the parts. All of this runs **on the device itself**: no audio is sent to us or to anyone.

**What the app stores on your device.** These stay **only on your device**, until you clear the app's data or uninstall it:
- the list's sort mode and your manual order;
- the separated parts of the songs you chose to separate: in the app's storage (the last 3) or in the folder you pick in Settings. You delete them with "Clear elements";
- the structure (BPM, beats, sections and phrases) of the songs you chose to analyze, so it opens instantly next time. You delete it with "Delete analysis";
- the structures you describe by hand in "Manual structure" (title, artist, genre, BPM and sections, in the emusicality format). You delete them with "Delete manual structure";
- the separation model, which comes with the app (on installs without it, only after you ask to download it).

None of it identifies you or is sent to us.

**Backup to your Google account.** If Android backup is on for your device, Android itself copies to your Google account **only the song structures (sections and phrases) and the list order**, and restores them when you reinstall the app or change devices. The backup is Google's, encrypted, and we have no access to it; you turn it off in Android settings (<https://support.google.com/android/answer/2819582>).

**Internet.** The app uses the internet only for:
- **ads** (see below);
- **downloading the separation model**, about 300 MB, only on installs that do not include it and only when you ask for it. The download comes from GitHub (<https://github.com/netstart/music-beat-android/releases>), which, like any website, receives the device's IP address and handles it under its own policy (<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>).
- **checking the structure catalog**, when you open a song that has no structure on the device yet: the app downloads from GitHub the public list of structures (<https://github.com/netstart/music-beat-android/tree/main/structures>), at most once a day, and, if the song is on it, that song's structure file. Nothing from the device is sent; like any website, GitHub receives the IP address and, in the second case, knows which catalog file was downloaded.
- **sending a manual structure to GitHub**, only when you tap "Send to GitHub": the app opens the browser on a **public** issue in the app's repository, pre-filled with the structure (title, artist and sections). Nothing is sent unless you publish it; once published it is visible to anyone, under your GitHub account, and GitHub handles it under its own policy (<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>).

**Ads.** The app shows a Google AdMob banner at the end of the main screen, after the content. There are no full-screen ads and no ads that interrupt the music.

The Google Mobile Ads SDK, operated by Google, may collect and share with Google, encrypted in transit (TLS):
- the IP address (to estimate the region);
- the device's advertising ID;
- device information;
- ad interactions (impressions and taps);
- diagnostics.

Google uses this data to show and measure ads and to prevent fraud. For this data, Google acts as an independent controller; we do not receive or store it. Personalized ads use Google's automated profiles, which make no decision with legal effects on you.

Where the law requires it (for example in the European Economic Area, the UK, Switzerland and some US states), the app shows Google's consent form (UMP) before requesting ads, including the option not to consent. If you decline, you will only see non-personalized ads. You can review your choice at any time in the menu › Ad privacy, and reset or delete the advertising ID in Android settings. How Google uses this data: <https://policies.google.com/privacy> and <https://policies.google.com/technologies/partner-sites>.

**Legal bases.**
- **Model download:** performing the feature you asked for (GDPR art. 6(1)(b); LGPD art. 7, V).
- **Personalized ads and access to device identifiers, where the law requires it:** your consent (GDPR art. 6(1)(a) and art. 5(3) of the ePrivacy Directive; LGPD art. 7, I), which you can withdraw at any time in the menu › Ad privacy, without affecting what was done before.
- **Non-personalized ads, measurement and fraud prevention:** legitimate interest in keeping the app free and secure (GDPR art. 6(1)(f); LGPD art. 7, IX), or consent where the law requires it.

**International transfers.** Google and GitHub may process data on servers outside your country, including in the US. Google relies on standard contractual clauses and the EU-U.S. Data Privacy Framework (<https://business.safety.google/adsprocessorterms/>), safeguards recognized by the GDPR (chapter V) and the LGPD (art. 33).

**Retention.** What stays on the device remains until you clear the app's data or uninstall it. Ad data is kept by Google for the periods in its policy (<https://policies.google.com/technologies/retention>).

**Security.** We have no server or database holding your information. All of the app's traffic with Google and GitHub is encrypted (HTTPS/TLS).

**What the app does NOT collect.** We do not collect name, e-mail, contacts, precise location, photos, microphone, camera or any sensitive data. There are no in-app purchases.

The Android permissions are:
- audio read access (`READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`);
- internet and network state (ads, the model download and the structure catalog);
- advertising ID (`AD_ID`, used by the Google Mobile Ads SDK).

**Children and teens.** The app is for ages 13 and up, is not directed to children and is not part of Google Play's Families program. We collect no data from anyone, including children under 13 (COPPA, in the US). If you are below your country's age of digital consent (between 13 and 16 in the EU), ask a parent or guardian to make the choice in the ads consent form, or choose not to consent. For teens in Brazil, processing follows their best interest (LGPD art. 14).

**Your rights.** Under the GDPR (arts. 15 to 22) you have the right of access, rectification, erasure, restriction, portability, objection and withdrawal of consent. The LGPD (art. 18) gives equivalent rights: confirmation of processing, access, correction, anonymization, blocking or deletion, portability, information on who the data is shared with, information on the option not to consent and its consequences, withdrawal of consent and objection.

Since we hold no personal data about you, most of these rights are exercised directly with the controls below:
- **What the app stored:** clear the app's data or uninstall it in Android settings.
- **Ad consent:** menu › Ad privacy.
- **Advertising ID:** Android settings › Privacy › Ads (reset or delete).
- **Data held by Google:** <https://myadcenter.google.com> and <https://myaccount.google.com>.

You can also write to the contact on the store page: we reply within one month (GDPR art. 12) or 15 days (LGPD art. 19). You may also complain to your data protection authority (in the European Economic Area: <https://edpb.europa.eu/about-edpb/about-edpb/members_en>; in the UK: <https://ico.org.uk>; in Brazil: <https://www.gov.br/anpd>).

**US residents (California and other states).** In the last 12 months, the only categories of personal information involved were identifiers (advertising ID, IP address), internet activity (ad interactions) and approximate geolocation, received by Google through the ads SDK. We do not sell data for money, but using these identifiers for cross-context behavioral advertising may count as a "sale" or "sharing" under the CCPA/CPRA and similar laws. To opt out, use the menu › Ad privacy ("Don't sell or share my data") or delete the advertising ID. We collect no sensitive personal information and do not discriminate against anyone who exercises these rights.

**Changes.** Changes to this policy are published at this address with a new date and version. If a change requires new consent, the app will ask for it.
