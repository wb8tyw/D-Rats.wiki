# D-Rats Internals - Protocols

This is still a work in progress.

## DDT2 Frame

The DDT2 frame is what is sent over the wire between D-rats clients and ratflectors.

The DDT2 Frame starts with the ASCII text "[SOB]" not including the quotes.

The DDT2 frame ends with the ASCII text "[EOB]" not including the quotes.

The data in the payload is Yencoded (Described below) to prevent data from being interpreted as control information.

### DDT2 Header

The header is the first 23 bytes of of the frame.  The payload is the rest of the frame.

* Byte 1 is a "magic" number.  It is 0xDD if the payload is zlib compressed before being yencoded.
* Bytes 2 and 3 is a 16 bit sequence number.
* Byte 4 is a sequence number.
* Byte 5 is a type.  Still don't know the types.
* Bytes 6 and 7, 16 bits, is the checksum of the data after any compression.
* Bytes 8 and 9, 16 bits, is the length of the data.
* bytes 10-18, 8 bits, are the source call sign.
* bytes 19-25, 8 bits, are the destination call sign.

If a call sign is less than 8 characters, it is padded to fill the space with the "~" tilde character.

Frame types: (Some from sessions/chat.py)
* 0   - T_DEF
* 1   - T_PING_REQ - Ping request (Used in Test frame)
* 2   - T_PING_RSP - Ping response
* 3   - T_PING_ERS - Ping error status?
* 4   - T_STATUS   - Status frame
* 8   - Used in Test frame
* 254 - Apparently a warm up frame.

For a station status frame, the first byte of the message is an ASCII station status value.
* '0' - Unknown
* '1' - Online
* '2' - Unattended
* '9' - Offline


## Yencode

The data stream for the payload is sent "Yencoded" over the wire.

What that means is that the if certain characters show up on the original data stream they are replaced with two characters.

The first character is an '=' or equals sign.

The second character is the original with an offset of 64 added to it and then truncated back to fit in 8 bits.

There is a set of characters that are always encoded, that set in python is  b"\x11\x13\x1A\00\xFD\xFE\xFF".

Other characters can also be encoded.

Decoding is simply a matter of detecting the equal signs, discarding them and subtracting the offset, and since the computers that run d-rats use two's complement negative numbers, if the result is negative add 256 to it.  The result should fit in 8 bits.

