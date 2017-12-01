## Users
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| username | string | not null, indexed |
| img_url | string | |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

## Stories
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| img_url | string | not null |
| external_url | string | not null |
| title | string | not null |

## Track
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| title | string | not null, indexed |
| lyrics | text | not null |
| artist_id | integer | not null |
| album_id | integer | |
| track_number | integer | |

## Albums
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| title | string | not null, indexed |
| img_url | string | |
| artist_id | integer | not null, indexed |
| release_date | datetime | not null |

## Artists
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| name | string | not null, indexed, unique |
| img_url | string | |

## Comments
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| body | text | not null, indexed |
| target_id | integer | not null, indexed |
| target_type | string | not null |

## Annotations
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| referent_id | integer | not null, indexed |
| body | text | not null |

## Referents
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| track_id | integer | not null, indexed |
| fragment | text | not null |

## CommentLikes
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| comment_id | integer | not null, indexed |

## AnnotationLikes
| column name | data type | details |
| ----------- |:---------:| -------:|
| id | integer | not null, primary key |
| author_id | integer | not null |
| annotation_id | integer | not null, indexed |