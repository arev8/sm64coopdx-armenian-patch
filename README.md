<div align="center">

# 🇦🇲 SM64CoopDX • Հայերեն

**Armenian localization by arev8**  
**Հայերեն թարգմանությունը՝ arev8**

[English](#english) · [Հայերեն](#armenian) · [SM64CoopDX](https://github.com/coop-deluxe/sm64coopdx)

<img src="lakitu.png" width="320" alt="Lakitu’s opening dialogue in Armenian — Լակիտուի առաջին խոսքերը հայերենով">

*Lakitu welcomes Mario • Լակիտուն ողջունում է Մարիոյին*

</div>

---

## English

From Lakitu’s first greeting to the closing credits, play SM64CoopDX in Armenian. This community translation adds Armenian lettering to dialogue boxes and the HUD, translates menus and notifications, and gives courses and stars Armenian names.

**This is a source patch.** You’ll need Git, a build environment and your own compatible US game ROM. The download contains no ROM or executable. Voices and mods are unchanged.

### Installation

1. Download this repository with **Code → Download ZIP** and extract it. Open a terminal in the folder containing `armenian.patch`.
2. Run the [commands below](#setup) to get the tested version of SM64CoopDX and apply the translation. If the check fails, stop and verify the revision before continuing.
3. Build the patched copy in `sm64coopdx` using the [Windows / MSYS2 guide](https://github.com/coop-deluxe/sm64coopdx/wiki/Compiling-%28Windows%29) or the [project wiki](https://github.com/coop-deluxe/sm64coopdx/wiki). Skip the guide’s source download step.
4. Launch the new build and choose **Options → Misc → Language → Armenian (Հայերեն)**.

Found a typo or text that runs off the screen? Open an issue with a screenshot, the course or menu name, and your suggested wording.

<a id="armenian"></a>

## Հայերեն

Լակիտուի առաջին ողջույնից մինչև ավարտական տիտրերը՝ խաղացե՛ք SM64CoopDX-ը հայերեն։ Խաղի երկխոսություններում և էկրանի ցուցիչներում ավելացվել են հայերեն տառեր։ Թարգմանվել են նաև ընտրացանկերը, ծանուցումները, մակարդակների ու աստղերի անունները։

**Այս փաթեթը փոփոխում է խաղի սկզբնաղբյուրը։** Անհրաժեշտ են Git, կոմպիլյացիայի միջավայր և խաղի ամերիկյան տարբերակի ձեր սեփական ROM ֆայլը։ Փաթեթը չի պարունակում ROM կամ գործարկվող ֆայլ։ Հնչյունավորումն ու մոդերը մնացել են անփոփոխ։

### Տեղադրում

1. Ընտրե՛ք **Code → Download ZIP** և բացե՛ք ներբեռնված արխիվը։ Տերմինալը բացե՛ք այն պանակում, որտեղ գտնվում է `armenian.patch` ֆայլը։
2. Կատարե՛ք [ստորև նշված հրամանները](#setup)՝ SM64CoopDX-ի փորձարկված տարբերակը ներբեռնելու և թարգմանությունը կիրառելու համար։ Եթե ստուգումը ձախողվի, նախ համոզվե՛ք, որ ճիշտ տարբերակն եք ներբեռնել։
3. Կոմպիլացրե՛ք խաղը `sm64coopdx` պանակում՝ հետևելով [Windows / MSYS2 ուղեցույցին](https://github.com/coop-deluxe/sm64coopdx/wiki/Compiling-%28Windows%29) կամ [նախագծի հրահանգներին](https://github.com/coop-deluxe/sm64coopdx/wiki)։ Բաց թողե՛ք սկզբնաղբյուրը ներբեռնելու քայլը։
4. Գործարկե՛ք խաղի նոր տարբերակը և ընտրե՛ք **Options → Misc → Language → Armenian (Հայերեն)**։

Եթե վրիպակ եք նկատել կամ տեքստը դուրս է գալիս էկրանի սահմաններից, գրե՛ք **Issues** բաժնում։ Կցե՛ք էկրանի պատկերը, նշե՛ք մակարդակի կամ ընտրացանկի անունն ու առաջարկե՛ք ուղղում։

<a id="setup"></a>

## Terminal commands · Տերմինալի հրամաններ

Tested patch base · Ստուգված տարբերակ — [`8cd6e59`](https://github.com/coop-deluxe/sm64coopdx/commit/8cd6e5977d9f920d51ca71f2c61801d019ed79c6)

```sh
git clone https://github.com/coop-deluxe/sm64coopdx.git
cd sm64coopdx
git switch --detach 8cd6e5977d9f920d51ca71f2c61801d019ed79c6
git apply --check ../armenian.patch && git apply ../armenian.patch
```

## Credits · Հեղինակներ

| Contribution · Աշխատանք | Author · Հեղինակ |
| --- | --- |
| Armenian translation · Հայերեն թարգմանություն | **arev8** |
| [SM64CoopDX](https://github.com/coop-deluxe/sm64coopdx) | Coop Deluxe Team & contributors |
| [sm64ex-coop](https://github.com/djoslin0/sm64ex-coop) | djoslin0 & contributors |
| Super Mario 64 | Nintendo |

Unofficial fan project, independent of Nintendo and the Coop Deluxe Team.  
Այս ոչ պաշտոնական նախագիծը ստեղծվել է խաղի սիրահարների կողմից՝ Nintendo-ից և Coop Deluxe Team-ից անկախ։
