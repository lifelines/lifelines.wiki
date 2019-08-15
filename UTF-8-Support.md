
# Terminology
<dl>
  <dt>UTF-8</dt>
  <dd>encoding characters with ISO/IEC-10646 or Unicode version 12.1 or later
    code points as a string of bytes.</dd>
<dt>UTF-16</dt>
<dd>encoding characters with ISO/IEC-10646 or Unicode version 12.1 or later
    code points as 16 bit characters</dd>
  <dt>latin1</dt>
  <dd>ISO/IEC-8859-1 encoding of 256 characters in 8 bit bytes</dd
</dl>

Areas of lifelines affected by UTF-8
===

1.  UI properly displaying translated messages
    Should we require that all messages gettext deals with are UTF-8
    is there a way to select between say latin1 and ISO-10646 depending on locale for messages
    Currently the *.po files are a mix of ISO-8859-1, 8859-2 and 8859-3 UTF-8, and even ASCII
2. UI properly display GEDCOM data in UTF-8
   UTF-8 characters have different display widths (typically 0,1, or 2)
   trimming information to fit in a displayed field requires locating char boundaries at the end of a string
3. Report Interpreter
    Identify and fix routines that deal with characters, but now return byte positions
4. gedlib/btree
   is this truly langiage  agnostic, or does it need to be utf-8 aware
5. properly manipulate UTF-8 text
   string constants, user records,..
6. importing files
   need to check and warn about invalid data when reading files
   scripts, gedcom files

   