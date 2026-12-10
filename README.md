<div align="center">
  <img src="https://i.imgur.com/gOZy3Jf.png" width="200" height="200"/>
</div>
<h1 align="center">Lib: DFreds Migrations</h1>

<h4 align="center">
  <a href="https://foundryvtt.com/packages/lib-dfreds-migrations">Install</a>
  ·
  <a href="https://discord.gg/Wq8AEV9bWb">Discord</a>
  ·
  <a href="https://dfreds-modules.com">Other Modules</a>
</h4>

<p align="center">
    <a href="https://github.com/DFreds/lib-dfreds-migrations/pulse"><img src="https://img.shields.io/github/last-commit/DFreds/lib-dfreds-migrations?style=for-the-badge&logo=github&color=7dc4e4&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/lib-dfreds-migrations/releases/latest"><img src="https://img.shields.io/github/v/release/DFreds/lib-dfreds-migrations?style=for-the-badge&logo=gitbook&color=8bd5ca&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/lib-dfreds-migrations/stargazers"><img src="https://img.shields.io/github/stars/DFreds/lib-dfreds-migrations?style=for-the-badge&logo=apachespark&color=eed49f&logoColor=D9E0EE&labelColor=302D41"/></a>
    <br/>
    <br/>
    <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FDFreds%2Flib-dfreds-migrations%2Freleases%2Flatest%2Fdownload%2Fmodule.json&query=%24.compatibility.verified&style=for-the-badge&logo=foundryvirtualtabletop&label=Foundry%20Version&color=%23fe6a1f"/>
    <br/>
    <br/>
    <a href="https://www.patreon.com/dfreds"><img src="https://img.shields.io/badge/-Patreon-%23f96854?style=for-the-badge&logo=patreon"/></a>
    <a href="https://www.buymeacoffee.com/dfreds"><img src="https://img.shields.io/badge/-Buy%20Me%20A%20Coffee-%23ff813f?style=for-the-badge&logo=buymeacoffee"/></a>
    <br/>
    <br/>
    <a href="https://discord.gg/Wq8AEV9bWb"><img src="https://img.shields.io/discord/1200171647022403664?style=for-the-badge&logo=discord&label=Discord&labelColor=%231c1e1f&color=%235865f2&link=https%3A%2F%2Fdiscord.gg%2FWq8AEV9bWb"/></a>
</p>

<p align="center">
    <b>Lib: DFreds Migrations</b> is a Foundry VTT library for running and tracking module data migrations.
</p>

## Overview

Lib: Migrations runs data migrations for a module when the shape of its stored
data changes. You register your module, define its migrations, and call the run
method. The library never runs migrations on its own. It keeps track of which
migrations have succeeded, so they are not applied twice.

This is a library. It does nothing on its own, so install it only if a module
requires it.

## Features

- Define and track versioned data migrations through a structured API
- Includes TypeScript type definitions in the repository

## Getting Started

### See the [documentation](https://www.dfreds-modules.com/developers/lib-migrations) page for details.
