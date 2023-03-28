## Definition
Selective disclosure is a from partial disclosure that has a different cryptographic fundament: a sort of cryptographic aggregator, not an accumulator. 

Selective disclosure is a list of field maps. You can choose to blind and publish every single field map, but you have to disclosure all the field maps, either blinded or published.

It is an aggregator because you have to disclosure all the blinded fields when you do the selective disclosure.

An ACDC attribute section can be a nested branch in a tree. Partial disclosure is the weaker version because you can either decide to disclose or not. Selective disclosure is more fine grained.

Source: distilled from ACDC Zoom meeting, date March 28, 2023