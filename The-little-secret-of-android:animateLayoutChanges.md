### ayuda para los casos que al cambiar el tamaño del child no lo anima.

https://proandroiddev.com/the-little-secret-of-android-animatelayoutchanges-e4caab2fddec

> layoutTransition.enableTransitionType(LayoutTransition.CHANG‌​ING); works indeed for nested layout just add it to your parent layout. however disappearing views will be out of sync you will see that when you gone a view the parent layout will finish first before the child. to fix this you also need to modify the child layout transition and set layoutTransition.setStartDelay(LayoutTransition.CHANGE_DISAP‌​PEARING, 0); by doing this appearing and disappearing will be in sync with parent and child.

### full code (min api 16)

```
horizontalContainer.getLayoutTransition()
            .enableTransitionType(LayoutTransition.CHANGING);
        // equivalent to animateLayoutChanges = true
        cancelView.setLayoutTransition(new LayoutTransition());

        cancelView.getLayoutTransition().setStartDelay(LayoutTransition.CHANGE_DISAPPEARING, 0);
```


