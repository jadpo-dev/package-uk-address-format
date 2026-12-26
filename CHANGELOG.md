# Changelog

## 1.0.1

- no change to what it offers

Jadpo 0.5 reserved the name `postal` for its standard library, so 1.0.0
doesn't compile on 0.5 or later. The one variable called that is renamed.
Nothing an app writes changes, and no address is laid out differently.

## 1.0.0

- first release

Lays out a UK address from Royal Mail's Postcode Address File as its Clear Addressing guidelines say, and sorts a
street's addresses, ported from uk-clear-addressing 4.2.1 (MIT, Ideal Postcodes) with its whole test suite.
