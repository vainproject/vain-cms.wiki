# Handling Menus

## Table of Contents

1. [Integration](#integration)
2. [Providing Menu Items](#providing-menu-items)
3. [Presenters](#presenters)
3. [Relevant Links](#relevant-links)

## Integration

The main integration part is done via `"dowilcox/knp-menu-laravel"` providing a ServiceProvider and a Menu Facade, see [Relevant Links](#relevant-links) for more information. Its tied together with Vain in the `Vain\Providers\MenuServiceProvider` like follows:

**Frontend** `menu.frontend`

```php
        $this->app->singleton('menu.frontend', function() {
            return Menu::create('frontend');
        });

        View::composer('app', function($view) {
            $handler = app('menu.frontend');
            $view->with('menu', $handler);

            Event::fire(new MenuHandlerWasCreated($handler, $view));
        });
```

**Backend** `menu.backend`
```php
        $this->app->singleton('menu.backend', function () {
            return Menu::create('backend');
        });

        View::composer('admin', function ($view) {
            $handler = app('menu.backend');
            $view->with('menu', $handler);

            Event::fire(new MenuHandlerWasCreated($handler, $view));
        });
```

The menu should only loaded if a specific view (frontend or backend) was requested and the menu is even necessary (for ajax requests its not). Therefore the loading callback is placed in an View Composer, for more information visit the [Laravel Documentation](http://laravel.com/docs/5.0/views#view-composers).

The menu handler is accessible at any time as a singleton from the service container by using `menu.frontend` and `menu.backend` instead of creating a new menu (as you will see in the original KnpMenu Docs) like this:

```php
        $factory = new MenuFactory();
        $menu = $factory->createItem('My menu');
```

You will also see that there is an event which is fired once a menu handler is created. It is the entry point for providing your own menus from any component of the app.

## Providing Menu Items

Providing your own menu items is as simple as listen to the `Vain\Events\MenuHandlerWasCreated` event with an event handler, for more information see [Laravel Documentation](http://laravel.com/docs/5.0/events#basic-usage). 

You can extend your Event Handler with the basic `MenuComposer` helper like so:

```php
        use Vain\Handlers\Events\MenuComposer as EventHandler;

        class YourMenuComposer extends EventHandler {
```

Doing so, the helper will give you access to the view using `$this->view` and to the menu handler using `$this->handler`. You also will need to implement two methods:

```php
    /**
     * @return void
     */
    abstract protected function composeBackendMenu();

    /**
     * @return void
     */
    abstract protected function composeFrontendMenu();
```

According to those two methods you can provide your menu items. See [KnpMenu Docu - Basic Menus](https://github.com/KnpLabs/KnpMenu/blob/master/doc/01-Basic-Menus.markdown) for further explanation.

**Example**

```php
/**
     * @return void
     */
    protected function composeBackendMenu()
    {
        $this->handler->addChild('user.admin')
            ->setUri('#')
            ->setLabel('user::user.title.index')
            ->setExtra('icon', 'users'); // font awesome icons

        $this->handler['user.admin']->addChild('user::user.title.index')
            ->setUri(route('user.admin.users.index'))
            ->setExtra('icon', 'circle-o'); // only supported with AdminLTE presenter

        $this->handler['user.admin']->addChild('user::role.title.index')
            ->setUri(route('user.admin.roles.index'))
            ->setExtra('icon', 'circle-o');

        $this->handler['user.admin']->addChild('user::permission.title.index')
            ->setUri(route('user.admin.permissions.index'))
            ->setExtra('icon', 'circle-o');
    }
```

**NOTE:** Labels are automatically translated using laravel's `trans()` method. If you do not need this just use `->setExtra('raw', true)` on the menu item of your choice.

## Presenters

You generally do not have to care about menu presenters. They are already implemented for Bootstrap 3 and AdminLTE.

## Relevant Links

* [KnpMenu Laravel on GitHub](https://github.com/dowilcox/KnpMenu-Laravel) (*Laravel ServiceProvider used for Integration*)
* [KnpMenu on GitHub](https://github.com/KnpLabs/KnpMenu) (*Core KnpMenu Component*)
* [KnpMenu Docu - Basic Menus](https://github.com/KnpLabs/KnpMenu/blob/master/doc/01-Basic-Menus.markdown)
* [KnpMenu Docu - Iterators and Manipulation](https://github.com/KnpLabs/KnpMenu/blob/master/doc/04-Iterators.md)