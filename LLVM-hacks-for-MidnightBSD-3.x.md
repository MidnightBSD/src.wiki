The switch from binutils has caused some issues with various ports.  Here are a few possible hacks one can use for mports.

compiler flags:
-fcommon

meson:
-Db_lundef=false

Binary ver
@${RM} ${WRKSRC}/binary.ver
