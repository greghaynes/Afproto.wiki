Welcome to the Afproto wiki!

## What is Afproto?

Afproto is a very simple data framing protocol, optimized for 8-bit microcontrollers, that provides message integrity checking and delimiting.

## How can I use it?

There are protocol bindings for embedded C, python, and go in the repository.

## How does it work?

Each packet is in the following format

| Header Byte | Length (1 byte) | CRC (1 byte) | Escaped Message (N bytes) | End Byte |

For large messages there is a special case where length is set to 0x00.

| Header Byte | 0x00 (1 byte) | Length (2 byte) | CRC (1 byte) | Escaped Message (N bytes) | End Byte |

Message escaping is done using standard escape char syntax where header, end, and escape chars are escaped. See the source code for the escape, header, and footer definitions.
