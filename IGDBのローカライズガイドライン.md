**[Read the Localization Guidelines in English](https://github.com/twitchtv/igdb-contribution-guidelines/wiki/Localization)**

**[한국어로 쓰인 로컬라이징 가이드라인은 여기에서 확인할 수 있습니다.](https://github.com/twitchtv/igdb-contribution-guidelines/wiki/IGDB의-데이터-로컬라이징)** (_Localization Guidelines in Korean_)

***
## 注意！
現時点では「Alternative Name（オルタナティブネーム）」にある「日本語タイトル・韓国語タイトル・ヨーロッパタイトル」を削除をしないでください。APIから消される事になるので、今はまだ「ローカライズデータ」と「Alternative Name（オルタナティブネーム）」両方に同じタイトルがあっても構いません。段階的にそこもちゃんと対応できるようにしますので今はまだご了承ください。

_データ自体が間違った場合もちろん削除していただいても大丈夫です。_

***

### 最初に 
IGDBのスタンダード言語はアメリカ英語となります。ユーザーは「Alternative Name（オルタナティブネーム）」のところに他言語のタイトルや略語などを入れられます。このタイトルは公式、非公式は問いません。しかし、「ローカライズデータ」では、公式にその地域・言語で発売されたデータのみを使用可能とします。

現時点では「ローカライズタイトル」と「ローカライズジャケット」を以下の地域・言語で提供できます：
* 日本・日本語
* 韓国・韓国語
* ヨーロッパ

タイトル・ジャケットは地域・言語ごとに一つのみとされてます。追加しようとするとエラーがでますので、ご注意ください。

_ローカライズデータは通常の24時間以内の確認とは異なりますので、ご了承ください。_

***

**タイトル**

各タイトルは必ずローカライズ（翻訳ではなく）でその地域の文字にしてください。日本語であれば漢字/かな、韓国語ならハングルで提供してください。
* ローマ字のタイトルは「General（ジェネラル）」にある「Alternative Name（オルタナティブネーム』」のところに入力してください。
* 「Stylized（スタイライズ）」のタイトルも「Alternative Name（オルタナティブネーム）」のところに入力してください。

ローカライズタイトルと翻訳されたタイトルは異なる場合があります。データ提供の際に翻訳されたタイトルではなく、ローカライズされたタイトルを入力する事に十分気をつけてください。

**例：**

*「[**龍が如く0誓いの場所**](https://www.igdb.com/games/yakuza-0)」は米国では「Yakuza 0」として販売されてます。この場合「龍が如く0」が日本語のローカライズタイトルとなります。ローマ字の「Ryuu ga Gotoku 0: Chikai no Basho」を「Alternative Name（オルタナティブネーム）」のところに入力してください。

*「[**小林さんちのメイドラゴン炸裂‼ちょろゴン☆ブレス**](https://www.igdb.com/games/miss-kobayashis-dragon-maid-burst-forth-choro-gon-breath?feature=short)」のタイトルに☆があり「Stylized Title（スタイライズ）」に分類されるので「Alternative Name（オルタナティブネーム）」のところに入力してください。ローカライズタイトルは「小林さんちのメイドラゴン炸裂‼ちょろゴンブレス」になります。

*「[**ゆるキャン 麓キャンプ場編**](https://www.igdb.com/games/laid-back-camp-virtual-fumoto-campsite)」の米国（IGDBスタンダード）のローカライズタイトルは「Laid-Back Camp: Virtual - Fumoto Campsite」で韓国では「유루캠Δ VIRTUAL CAMP ～산기슭 캠핑장 편～」として発売されました。

英語のガイドラインでは日本語タイトルによくある[シンボルやローマ字のガイドライン](https://github.com/twitchtv/igdb-contribution-guidelines/wiki/Japanese-Spelling:-Romanization#symbols-and-roman-letters-in-japanese-original-titles)が詳しく書いてあるのでぜひ確認してください。

_韓国語のローマ字ガイドラインは現在製作中。_


EU（ヨーロッパ）はいわゆるPALリージョンに発売されたタイトル・ジャケットとなります。国をさしてないので、現時点ではタイトルは英語のままでお願いします。
* 他言語（ドイツ語・フランス語など）を提供したい場合「Alternative Name（オルタナティブネーム）」のところに入力してください。
* ローカライズデータに新たな地域・言語を増やして欲しい場合、ぜひ[「UserVoice](https://twitch.uservoice.com/forums/929953-igdb?category_id=389353)」にて声を聞かせてください。

**例：**

* EUでは「[**Ratchet & Clank: Going Commando**](https://www.igdb.com/games/ratchet-clank-going-commando)」は「**Ratchet & Clank 2: Locked and Loaded**」というタイトルで発売されました。そのため「EU」タイトルは「」となります。
* 「[**Bully**](https://www.igdb.com/games/bully)」はEUリージョンでは「**Canis Canem Edit**」として発売され、IGDBの「EU」タイトルは「」となります。
* 「[**Pokémon Sun**](https://www.igdb.com/games/pokemon-sun)」は国によって様々なタイトルがありますが、EUリージョンでの英語発売は「[Pokémon Sun](https://www.igdb.com/games/pokemon-sun)」のままで発売されたので、この場合「EUタイトル」は空欄でお願いします。しかし、日本では「**ポケットモンスターサン**」というタイトルで発売されているので日本タイトルは「**ポケットモンスターサン**」とします。

NAタイトル（IGDBスタンダード）の情報は必ず「General（ジェネラル）」のところに入力してください。NA発売がなかった場合、言語のタイトルをラテン文字で入力してください。

_**NAタイトルとEUリージョンの英語発売タイトルが同じだった場合、「EUタイトル」を空欄でお願いします。**_

**例：**

* DSゲームの「[**Onegai My Melody: Yume no Kuni no Daibouken**](https://www.igdb.com/games/onegai-my-melody-yume-no-kuni-no-daibouken)」は日本で発売されましたが、海外発売はなかったためローマ字のタイトルはIGDBスタンダードとなります。
* 「[**Bienvenue chez les Ch’tis**](https://www.igdb.com/games/bienvenue-chez-les-chtis/)」はフランスのパーティーゲームで、フランス国内のみで発売されたため、フランス語のタイトルはIGDBスタンダードとなります。

***

### ジャケット

ローカライズジャケットは元々あるIGDBスタンダードの[**ガイドライン**](https://github.com/twitchtv/igdb-contribution-guidelines/wiki/Cover)に従って提供してください。
**注意点：**
* ジャケットのタイトルとローカライズタイトルが一致することを必ず確認してください。
* サイズは最低600x800、3:4解像度、機種・会社ロゴ無し、年齢レーティング無し。
* 自作のジャケットの場合、必ず公式画像やタイトルデザインを使用し、ファンアートは絶対に使わないように気をつけてください。
* 可能な限りゲームソフトは発売当初のジャケットを提供してください。
* 限定盤・追加パック・シーズンなどのページを除いて、メインソフトのページには必ずメインのジャケットを使用します。
* 場合によって、ジャケットに記載されているタイトルと実際のゲームソフトのタイトルが異なる場合がありますが、正式な情報さえであればそのままOKとします。


**例：**

* 「[**Until Dawn**](https://www.igdb.com/games/until-dawn)」の日本語タイトルには英語と漢字の両方あるので、この場合は「Until Dawn 惨劇の山荘」を日本語ローカライズタイトルとして使わせていただきます。
* 人気タイトルの「[**Resident Evil 2**](https://www.igdb.com/games/resident-evil-2)」と「[**Final Fantasy**](https://www.igdb.com/games/final-fantasy-vii)」のような現地でもローマ字のままで知られているソフトの場合、ローカライズタイトルはローマ字ではなく、カナとさせていただきます。
* 「[**Persona 2: Innocent Sin**](https://www.igdb.com/games/persona-2-innocent-sin)」の日本ジャケットには「ペルソナ2 罪 Innocent Sin」と記載されていますが、実際の日本タイトルは「ペルソナ2 罪」ですので、英語の部分を除いて日本語タイトルを入力してください。

![cover2](https://user-images.githubusercontent.com/27626513/185990767-420dfdcd-6e00-498a-809b-d800834741fd.jpg)

_**以上の例以外のレアケースの場合、一旦チーム内で話し合い後判断します。**_

***

![cover_example_loc_JP2](https://user-images.githubusercontent.com/27626513/185991090-c19d3012-2e73-4155-b552-7717656c3bfd.jpg)

***

**データの削除**

ローカライズデータを削除する場合、全ローカライズデータを消す事になります。削除する場合は、必ずソースやリンクを説明と共にコメント欄に入力してください。