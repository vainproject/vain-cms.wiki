# Project Setup and Maintenance

*You already have the Vain ready for development? Start contributing! Get a feeling for the platform by reading the [Deep Dive Development](deep-dive-development) guide.*

## Table of Contents

1. [Introduction](#introduction)
2. [Dependencies](#dependencies)
    - [Backend](#backend)
    - [Frontend](#frontend)
3. [Database](#dependencies)
    - [Migration](#migration)
    - [Seeding](#seeding)
4. [Asset Management](#asset-management)
5. [Testing](#testing)
6. [You did it!](#you-did-it)
    - [Where to go from here?](#where-to-go-from-here)

## Introduction

These steps are generally required multiple times. You will need to follow them in sequential order if you boot your Homestead VM for the first time. Later on you may need some of them for maintaining the development environment and to complement your development work.

**NOTE:** All of the following steps are performed through an SSH connection to your Homestead VM. To open a SSH connection fire up your terminal and type `homestead ssh`.

## Dependencies

All dependency management tools have to **run from the project root**. We use the following dependency management tools for both backend and frontend:

* [Composer](https://getcomposer.org) / [Repository](https://packagist.org) for Backend
* [NPM](https://www.npmjs.com) for Frontend
* [Bower](http://bower.io) / [Repository](http://bower.io/search/) for Frontend

**NOTE:** All of them are shipped with Homestead out of the box.

### Backend

Install all PHP backend dependencies with the command `composer install` or `composer update`respectively. It reads its dependencies out of the `composer.json` file.

*Examples: `laravel`, `phpSpec`, `entrust`*

Please don't `.gitignore` the `composer.lock` file. Commit it to the repository. It is necessary to install correct dependency versions in production.

For more Information about Composer visit the [Composer Documentation](https://getcomposer.org/doc/).

### Frontend

Why using two dependency managers for the frontend? You can not really differentiate the two dependency managers in general. But for the Vain project you can think of them like the following.

**NPM the Node Package Manger**

..is used to install all system level requirements. Those are necessary to build the frontend but are not required to actually run it. You can think of them as **compile-time dependencies**. Install those by running the command `npm install` in your terminal. It reads its dependencies out of the `package.json` file.

*Examples: `grunt`, `less`*

For more Information about NPM visit the [NPM Documentation](https://docs.npmjs.com).

**Bower**

..is used to install all frontend frameworks upon which the UI and UIX is built. You can think of them as **runtime dependencies**. Install those using the `bower install` command. It reads its dependencies out of the `bower.json` file.

*Examples: `bootstrap`, `AdminLTE`*

For more Information about Bower visit the [Bower Documentation](http://bower.io/docs/api/).

## Database

### Migration

### Seeding

## Asset Management

To get an in-depth guide how to handle assets read the [How to Elixir](how-to-elixir) guide.

## Testing

To get more information about testing read the [Testing Techniques](testing-techniques) guide.

## You did it!

Very well, you are ready for development. If you need assistance for some maintenance processes you can come back and use this page as an cheatsheet anytime you want.

### Where to go from here?

Start contributing! Get a feeling for the platform by reading the [Deep Dive Development](deep-dive-development) guide.