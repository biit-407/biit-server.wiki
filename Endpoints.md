Find here the current progress of endpoints:

## /authorization

## /account
* POST (CREATION)
* GET (FETCH)
* PUT (CHANGE)
* DELETE (DELETE)

## /ban (REQUIRES AUTH)
* POST (HAN BAMMER)
* PUT (REMOVE BAN)

## /community
* POST (CREATION)
* GET (FETCH)
 * RETURNS: users in community, description, code of conduct
* PUT (CHANGE) (REQUIRES AUTH)
* DELETE (DELETE)

## /community/<community_id>/join
* POST (JOIN)

## /community/<community_id>/leave
* POST (LEAVE)

## /profile
* GET (FETCH)
* PUT (EDIT)