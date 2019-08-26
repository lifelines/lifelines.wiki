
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

# Areas of lifelines affected by UTF-8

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
<dd>Count characters and convert byte positions to character positions.
This is a very low level activity and may be best handled with inline coding.
The observation that characters start with a byte  with the top 2 bits set, or the top bit 0
or the converse the top two bits are not 10 is a simple test.
</dd>
<dt>RTRIM</dt>
<dd>Trim UTF-8 characters from end of a string
<br>This is a simple process similar to RCNT, except that it may be coupled with
computations of string display width which is more complicated.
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
When used with RTRIM
</dd>
</dl>  

# Issues
A character is a very elusive thing in UTF-8. First, each UTF-8 character is 1 to 4 bytes long. Next,
legacy grapheme's are a number of UTF-8 characters which together make up a user perceived visual character.
Then there are extended grapheme clusters which were added later and include yet more rules for determining breaks between visual characters. Splitting up these text elements as separate characters will essentially corrupt the data. Libraries exist to handle this situation. Ans some seem to handle it.

The libraries I've seen to detect character breaks require conversion from UTF-8 to UTF-16 first.

Despite the original goal of each code point represents a unique character, the Unicode standards now have equivalence classes of characters which are the 'same' (e.g. there is a code point for é, but it is also represented by a grapheme, e followed by a combining character acute). There are also equivalence classes of
characters of things that are the same in many cases.  For example for string comparison a ff and the ligature ﬀ should compare equal. There are even algorithms to 'Normalize' strings for the purposes of comparison.

We may need yet another data type for unicode string to manage having an internal representation and a external representation.

