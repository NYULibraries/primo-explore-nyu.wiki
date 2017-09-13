CSS recipes

## Disable login

```
prm-alert-bar,
prm-user-area {
  display: none !important;
}
```

## Hide language settings

```
prm-user-area .user-language,
prm-change-lang {
  display: none;
}
```

## Disable built-in e-Shelf

```
.pin-button,
prm-favorites-labels,
prm-search-bookmark-filter a[aria-label='Go to my favorites'],
prm-search-bookmark-filter a[aria-label="nui.favorites.goFavorites.tooltip"],
prm-favorites md-tab-item:first-child {
  display: none !important;
}
```

If you've changed the Back Office value of `nui.favorites.goFavorites.tooltip` then make sure you change the value of `Go to my favorites` to the new value.

## Hide tags

https://knowledge.exlibrisgroup.com/Primo/Knowledge_Articles/How_to_disable_the_tags_in_Primo_classic_and_new_UI

```
[aria-label="Tags"],
#tags,
a.md-button[aria-label="Tags"],
a.md-buttom[aria-label="nui.mainmenu.label.tags"] {
  display: none;
}
```

If you've changed the Back office value of `nui.mainmenu.label.tags` then make sure you change the value of `Tags` to the new value.
