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


# Protocol path

## messages

### High level
Outgoing
1. Message gets created in Drafts folder.
   ui/main_messages.py
2. Message gets moved from a folder to the OutBox folder or message is directly queued for sending.
   ui/MainMessages/MessagesTab/_snd_msg()
     * Requires a filename.
     * Gets an recipient (string object) for the filename.
     * Tries to lock message, abort if message is locked.
     * Emits a get-station-list signal which returns a dictionary of station objects keyed by the radio port.
        * The emit method is from Gobject.
     * The station objects are extracted from 
     * If the recipient is in stations, a remove is done.
       Then an insert is done to bring it to the front list.
       This is confusing if recipient is not a station object.
     * unlocks the message
     * Emits a user-send-form signal (station, port, file_name, "foo")

   msgrouting/MessageRouter/_send_form
     * Emits a user-send-form signal (call, port, filename, "Foo")

3. Something finds the messages in the Outbox folder and attempts to send them?
   Still unknown what triggers this.

4. Mainapp/__user_send_form handles the signal from the above.
   It looks up a SessionManager object for a port name.
   mainapp stores SessionManager objects in an dict of tuples indexed by the radio portname.
   The tuple members are a SessionManager object and a SessionCoordinator object.
   This is setup sometime earlier.
   This calls the send_form(station, filename, sessionname) option for the
   SessionCoordinator object for the radio port.
 
5. SessionCoordinator/send_form
   This creates a form.FormTransferSession and starts a thread with it.
   The filename for the form is added the head of the list
   A thread is started with sm.start_session(name: name, dest, cls: formTransferSession object)
   start_session creates a cls(name) object
   calls _register_session(session, dest, "new,out") to return a session id.
   Then calls control.new_session(session) and if that fails calls _deregister_session(session id)

7. FormTransferSessionClass inherits from FileTransferSessionClass, which inherits from StatefulSession.
   StatefulSession inherits from Session.

   new_session creates a frame with a thread object.
   And starts a loop of up to 10 times.
      It calls outgoing() which sends the frame on the transport.
      waits up to 10 seconds for the internal flag to be true.
      Then clears the internal flag.
      session.wait_for_state_change(wait_time) 5 seconds for first time, 15 for subsequent times.
      Get the state of the session.
         closed: Give up.
         sync: set wait to 15 and retry
         else assume good, set state to be "OPEN" return True
   If not good after 10 tries, set state to close and returns false.


   


   


6. Once the message is sent it is put in the sent folder.

Incoming:
1. Something detects an incoming message.
2. Something starts putting the message in the Inbox folder
3. Something tells the sender that the message is received.



Application module
    transport(pipe, params)

    chunk = transport.get_input
    
    parse_blocks:
       Looks for ddt2 encoded header and decodes it.
       (blocks without a ddt2 encoded header are not processed by this module)
       blocks are put in a DDT2EnciodedFrame object.



