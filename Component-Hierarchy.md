# Component Hierarchy

## General
+ `App`
  + `NavBar`
  + `MainPage` (all other Components are rendered inside here)
  + `Footer`

## Session Form
+ `SessionFormContainer`
  + `SessionForm`

---

## Dashboard / Profile
+ `IndexContainer`
  + `FeaturedStoryIndex`
  + `LatestStoryIndex`
  + `TopSongIndex`

---

## Story Show
+ `StoryShowContainer`
  + `StoryShow`

---

## Song Show
+ `SongShowContainer`
  + `SongShow`
    + `AnnotationShow`

---

## Song Form
+ `SongFormContainer`
  + `SongForm`

---

## Annotation Form
+ `AnnotationFormContainer`
  + `AnnotationForm`

---

## Song Search
+ `SongSearchIndexContainer`
  + `SongSearchIndex`
    + `SongSearchIndexItem`
