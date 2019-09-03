
# Terminology
<dl>
  <dt>UTF-8</dt>
  <dd>encoding characters with ISO/IEC-10646 or Unicode version 12.1 or later
    code points as a string of bytes.</dd>
<dt>UTF-16</dt>
<dd>encoding characters with ISO/IEC-10646 or Unicode version 12.1 or later
    code points as 16 bit characters</dd>
  <dt>latin1</dt>
  <dd>ISO/IEC-8859-1 encoding of 256 characters in 8 bit bytes</dd>
<td>grapheme</dt>
<dd>Unicode recognizes that what a user perceives as a character may take more than one Unicode character
to represent it. A grapheme is a user perceived character, i.e. a character and its modifiers. 
</dl>

# Areas of lifelines affected by UTF-8

<dl>
<dt>UI properly displaying translated messages</dt>
<dd>Should we require that all messages gettext deals with are UTF-8
    is there a way to select between say latin1 and ISO-10646 depending on locale for messages
    Currently the *.po files are a mix of ISO-8859-1, 8859-2 and 8859-3 UTF-8, and even ASCII</dd>
<dt>UI properly display GEDCOM data in UTF-8</dt>
<dd>UTF-8 characters have different display widths (typically 0,1, or 2)
   trimming information to fit in a displayed field requires locating graphemes at the end of a string</dd>
<dt>Report Interpreter</dt>
<dd>Identify and fix routines that deal with characters, but now return byte positions so they essentially return grapheme break counts</dd>
<dt>gedlib/btree</dt>
<dd>is this truly language agnostic, or does it need to be utf-8 aware</dt>
<dt>properly manipulate UTF-8 text</dt>
<dd>string constants, user record data.. </dd>
<dt>importing files</dt>
<dd>need to check and warn about invalid data when reading files
   scripts, gedcom files</dd>
</dl>

# Remedies Required on UTF-8 character strings

The changes needed fall into a few general categories.
<dl>
<dt>RCNT</dt>
<dd>Count characters and convert byte positions to character positions.
This may be a low level task best inlined for efficiency. While it's trivial to count UTF-8 characters,
it is a bit more work to count character breaks, and seems to require converting characters to UTF-16 as most unicode libraries to check a character require UTF-16 input.
</dd>
<dt>RTRIM</dt>
<dd>Trim UTF-8 characters from end of a string
<br>This is a simple process similar to RCNT, but with the objective of counting display width, rather than graphemes themselves.
</dd>
<dt>RWARN</td>
<dd>Scan a string and issue warnings if data is not a valid UTF-8 string</dd>
A yes/no answer to is this string valid is a simple call to mbstowcs(). However,
providing information about the location of the bad data requires scanning the string
character by character using mbtowc(), or doing the checks with a block of code so
we can actually deliver information about why a character is bad. Not only do the afore
mentioned routines just fail if a bad char is found, they don't reveal why, or how far to move ahead
to continue checking the string for additional errors. If we don't care why a simple stumble
forward approach (advance to the start of the next character) may be sufficient.</dd>
<dt>RWIDTH<\dt>
<dd>determine the display width of a UTF-8 string
<BR>
This is found by a call to wcswidth(), yes you have to convert the UTF-8 string to UTF-16
and then call wcswidth() or wcwidth(). wcswidth() simply fails if a non-printable character is found.
</dd>
</dl>  

# Issues
A character is a very elusive thing in UTF-8. First, each UTF-8 character is 1 to 4 bytes long. Next,
legacy grapheme's are a number of UTF-8 characters which together make up a user perceived visual character.
Then there are extended grapheme clusters which were added later and include yet more rules for determining breaks between visual characters. Additionally you can
join multiple graphemes with a joining character to create even larger 'characters'. Here when we talk about counting characters, it needs to mean counting breaks between graphemes. Otherwise if we count UTF-8 characters we still run the risk of splitting a line in a way that corrupts the data.
Libraries exist to handle this situation. And some seem to handle it.

The libraries I've seen to detect character breaks require conversion from UTF-8 to UTF-16 first.

Despite the original goal of each code point represents a unique character, the Unicode standards now have equivalence classes of characters which are the 'same' (e.g. there is a code point for é, but it is also represented by a multiple character grapheme, e followed by a combining character acute). Unicode defines equivalence classes of graphemes that are the same and classes of graphemems in many cases.  For example for string comparison a ff and the ligature ﬀ should usually compare equal. The Unicode standard defines algorithms to 'Normalize' strings for the purposes of comparison.

We may need yet another data type for unicode string to manage having an internal representation and a external representation. On the other hand, scripts may be a low enough overhead to allow using UTF-8, and just convert multibyte characters to UTF-16 if needed to calculate it's width, or lookup properties.

