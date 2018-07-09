# Check Credentials

**URL** : `/login/admin` or `/login/user` (depends on account type)

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response

**Code** : `200 OK`

## Error Response

**Condition** : Invalid credentials

**Code** : `401 UNAUTHORIZED`

**Condition** : User account is used for admin login or vice-versa.

**Code** : `403 FORBIDDEN`