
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

<dl>
<dt>UI properly displaying translated messages</dt>
<dd>Should we require that all messages gettext deals with are UTF-8
    is there a way to select between say latin1 and ISO-10646 depending on locale for messages
    Currently the *.po files are a mix of ISO-8859-1, 8859-2 and 8859-3 UTF-8, and even ASCII</dd>
<dt>UI properly display GEDCOM data in UTF-8</dt>
<dd>UTF-8 characters have different display widths (typically 0,1, or 2)
   trimming information to fit in a displayed field requires locating char boundaries at the end of a string</dd>
<dt>Report Interpreter</dt>
<dd>Identify and fix routines that deal with characters, but now return byte positions</dd>
<dt>gedlib/btree</dt>
<dd>is this truly langiage  agnostic, or does it need to be utf-8 aware</dt>
<dt>properly manipulate UTF-8 text</dt>
<dd>string constants, user records,..</dd>
<dt>importing files</dt>
<dd>need to check and warn about invalid data when reading files
   scripts, gedcom files</dd>
</dl>
# Remidies Required on UTF-8 character strings
The changes needed fall into a few general categories.
<dl>
<dt>RCNT</dt>
<dd>Count characters and convert byte positions to character positions</dd>
<dt>RTRIM</dt>
<dd>Trim UTF-8 characters from end of a string</dd>
<dt>RWARN</td>
<dd>Scan a string and issue warnings if data is not a valid UTF-8 string</dd>
<dt>RWIDTH</dt>
<dd>determine the display width of a UTF-8 string</dd>
</dl>  