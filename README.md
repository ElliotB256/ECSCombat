
<div align="right">
  <details>
    <summary >🌐 Language</summary>
    <div>
      <div align="center">
        <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=en">English</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=zh-CN">简体中文</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=zh-TW">繁體中文</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=ja">日本語</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=ko">한국어</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=hi">हिन्दी</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=th">ไทย</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=fr">Français</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=de">Deutsch</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=es">Español</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=it">Italiano</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=ru">Русский</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=pt">Português</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=nl">Nederlands</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=pl">Polski</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=ar">العربية</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=fa">فارسی</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=tr">Türkçe</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=vi">Tiếng Việt</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=id">Bahasa Indonesia</a>
        | <a href="https://openaitx.github.io/view.html?user=ElliotB256&project=ECSCombat&lang=as">অসমীয়া</
      </div>
    </div>
  </details>
</div>

# ECSCombat

A sci-fi battle simulation, using Unity's ECS framework.

[![A preview image](https://img.youtube.com/vi/S2RJfbJly_A/0.jpg)](https://www.youtube.com/watch?v=S2RJfbJly_A)

A video of an infinite battle can be seen [here](https://www.youtube.com/watch?v=S2RJfbJly_A).

## Suggestions of what to look at:

* Different AI behaviours can be found in `Battle/AI`.
* Combat systems are found in `Battle/Combat`. This includes different types of weapon (projectile/instant), weapon effectiveness based on range, intercepting attacks with shields.
* Equipment and gear are found in `Battle/Equipment`. Ships can have different equipment attached, and these can have effects like changing the speed or turn rate of ships. Equipment can be damaged and disabled when a ship is attacked, eg damaged engines result in ships being crippled.

## Technical details:

* Unity 2020.1.0b7
* Universal Render Pipeline (ship shaders in shader graph)

## A word of caution!

This project was originally started as a way for me to practice programming in the ECS (Entity-Component-System) style, back when the Unity Entities package was still very young.
Since it began, there have been substantial changes to both the Unity Entities API and what is considered best practice.
I've made an effort to keep things updated when I can, but given my finite amount of free time there will invariably be some places which are in need of work.
So, by all means take inspiration from it, but bear in mind there may be a better way to do some things!

## Final Acknowledgements

Some of the sprites are made by me, but the good looking ones were taken from [here](https://opengameart.org/content/spaceships-1) where they are accredited to [Wuhu](https://opengameart.org/users/wuhu).
