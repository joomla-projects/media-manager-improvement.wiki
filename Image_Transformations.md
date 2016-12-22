> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

# Task: Image Transformations
Images (and files) should be transformed using actions (rotate, thumbnail) that are chainable (returning the image or file to the next action in line), where
there is perhaps a workflow manager that allows on how these actions are chained (in what order, what happens when one action breaks the chain). Each action
should have an `execute($image)` method that returns the modified `$image`. There should be an interface `Joomla\MediaManager\Image\ActionInterface` (in
`libraries/vendor/joomla-projects`).

The actions should not be callable via an observer / observable pattern, but a Chain of Command - each action is able to execute its command on a file (via. Plugins are then called upon from within the Media Manager panes when uploading new images, but also when detecting already uploaded images via FTP or git (import).

New actions could also be added via Joomla plugins in the end. For instance, a new plugin could add 4 or 5 different actions in a subfolder `actions/`. 

- Action class for creating thumbnails
- Action class for rotating images
- Action class for for scaling images
- Action class for for cropping images
- Demo plugin which adds an action for adding watermarks
- Plugin for creating multiple images for responsiveness, with chained actions

## Sample action class
This is a sample action class:
```php
namespace Joomla\MediaManager\Image\Action;

class Rotate implements Joomla\MediaManager\Image\ActionInterface
{
    public function execute($image, $rotation)
    {
        if (empty($rotation))
        {
            return $image;
        }

        JImage::rotate($image->getFile(), $rotation); // @todo: Untested code
        
        return $image;
    }
}
```

If a third party plugin is defining a new action (or overriding one of the existing actions like the action `rotate` above), a plugin can do so using something
like the following:

```php
class PlgMediaManagerEditorFoobar extends JPlugin
{
    public function onMediaManagerEditorCollectActions(\Joomla\MediaManager\Image\ActionManager &$actionManager)
    {
        $actionManager->addAction('rotate', new Foobar\Plugin\Execute);
    }
}
```

Namespaces are no obligation, but modern.


## Chaining actions
Every action is inserted into the `ActionManager` via calls like `addAction`:

```php
namespace Joomla\MediaManager\Image;

class ActionManager
{
    public function addAction($actionName, $actionObject, $context = []) {}
    public function removeAction($actionName, $actionObject) {}
}
```

Next, every image (aka image file) will be wrapped in an `Image` class that will be able to call upon 

```php
namespace Joomla\MediaManager;
class Image
{
    protected $imageFile;
    protected $actionManager;

    public function __construct($imageFile, \Joomla\MediaManager\Image\ActionManager $actionManager)
    {
        $this->imageFile = $imageFile;
        $this->actionManager = $actionManager;
    }

    public function __call($methodName, $methodArguments)
    {
        if ($this->actionManager->hasAction($methodName)) {
            $action = $this->actionManager->getAction($methodName);
            call_user_func([$action, 'execute'], $methodArguments);
        }
    }
}
```

Now the end goal of all this is to allow for a sample usage like this from the command-line:
```php
$image->rotate(45)->crop(2, 1)->nonexisting()->optipng()->copy('%1_bak.png');
```

So for every method that is called upon within an `Image` object, the method will come from another `Action` class. Actions that do not exist (`nonexisting`)
will be ignored (or possibly in Debug Mode throw an exception). 

## Draft idea
It might be that actions should be available when uploading images in the backend, but not when uploading them via FTP. This leads to the conclusion that the
execution of those actions (not the actions themselves) is always taking place in a certain context (`$context`). On the other hand, if chaining actions is
made configurable, this context is irrelevant because configured by the user.
