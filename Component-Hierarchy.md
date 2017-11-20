# Component Hierarchy

## General
+ `App`
  + `NavBar`
  + `MainPage` (all other Components are rendered inside here)
  + `Footer`

## Signup Form
+ `SignupFormContainer`
  + `SignupForm`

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

## Track Show
+ `TrackShowContainer`
  + `TrackShow`
    + `AnnotationShow`
    + `CommentsShow`

---

## Track Form
+ `TrackFormContainer`
  + `TrackForm`

---

## Album Show
+ `AlbumShowContainer`
  + `AlbumShow`

---

## Album Form
+ `AlbumFormContainer`
  + `AlbumForm`

---

## Artist Show
+ `ArtistShowContainer`
  + `ArtistShow`

---

## Artist Form
+ `ArtistFormContainer`
  + `ArtistForm`

---

## Annotation Form
+ `AnnotationFormContainer`
  + `AnnotationForm`

---

## Comment Form
+ `CommentFormContainer`
  + `CommentForm`

---

## Track Search
+ `TrackSearchIndexContainer`
  + `TrackSearchIndex`
    + `TrackSearchIndexItem`
