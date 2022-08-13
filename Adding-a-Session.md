Sessions are how redsea manages accounts and/or virtualized/spoofed devices. There are 4 types of session, but only 3 are viable for users.

1. Desktop Session
1. TV Session
1. Mobile Session

# Adding Sessions
- All of the following commands must be done inside the redsea folder containing `redsea.py`
- Note that when naming sessions, you must not include a space or special character.

## Desktop Session
A Desktop session has the ability to download regular FLAC, and AAC. Here is how you would add a Desktop session:

Create a new session with the following command:
```
python3 redsea.py auth add
```

It will ask you which type of session. For a Desktop session, type `d` and press enter.

The next prompt will be for your username which is your email. Type your email and press enter. The next prompt will be for your password. It will not be shown or stored in plaintext. Type your password and press enter. The final prompt will ask for a name, be sure to not use a space and name it something you will remember and that will signify that it is a Desktop session.

## TV Session
A TV session has the ability to download MQA, and *Proper* Dolby Atmos. By "proper" I mean the EAC-3-JOC codec, which contains spatial audio objects. It cannot download regular FLAC, or AAC. Use a Desktop or Mobile session for those codecs. Here is how you would add a TV session:

Create a new session with the following command:
```
python3 redsea.py auth add
```

It will ask you which type of session. For a TV session, type `t` and press enter.

The next part will present you a url to link your Tidal account. By following this link and using the link code to link your account, it will automatically grant access and redsea will prompt you for a name for the session. Be sure to not use a space and name it something you will remember and that will signify that it is a TV session.

## Mobile Session
A Mobile session has the ability to download MQA, FLAC, Sony 360 RA, *bad* Atmos files, and AAC. By "bad" Atmos files I mean it grabs AC-4 files which are a slightly wider version of a Stereo song. No objects are embedded on an AC-4 file and they are very useless without proper a decoder.

Create a new session with the following command:
```
python3 redsea.py auth add
```

It will ask you which type of session. For a Mobile session, type `m` and press enter.

The next prompt will be for your username which is your email. Type your email and press enter. The next prompt will be for your password. It will not be shown or stored in plaintext. Type your password and press enter. The final prompt will ask for a name, be sure to not use a space and name it something you will remember and that will signify that it is a Mobile session.

## Web Session
Web sessions are deprecated and will not work.