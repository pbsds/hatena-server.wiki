When the Flipnote client calls out to the Flipnote server it requests resources with the UGO extension.  These resources respond with a mixture of binary and tab/newline delimited text.

A typical UGO file looks like this:
* Header
* Table of Lengths
* Section #1 (Table of Contents) + NULL padding zipaligning the length by 4
* Section #2 (Embedded files) + NULL padding zipaligning the length by 4

UGO files without Section #2 has been seen, but none without #1

## Header
The header describes the structure of the UGO file

### Magic
The header contains the MAGIC and number of sections in the UGO file.
No UGO file is seen with more than 2 sections, namely the Table of Contents and Extra Data section.

| Length | Type      | Description          |
| :----: |:---------:|----------------------|
| 4      | string    | Magic = "UGAR"       |
| 4      | uint32 LE | Number of sections   |

### Table of Lengths
Following the Header comes a table containing the length in bytes of each section in the file. There are as many entries here as told in "Number of sections" in the Header.

Each entry looks like this:

| Length | Type      | Description          |
| :----: |:---------:|----------------------|
| 4      | uint32 LE | Length of section    |

## Sections
Here is where the actual data stored.
The offset to each section is: 8 + (4 * number of sections) + lengths of all previous sectionlengths each zipaligned to 4

### Section #1, Table of Contents

Read as a textfile. Each line contains tab separated values stored in plain text. URLs, numbers and strings can be found here.
All the strings shown on the DSi are are UTF-16LE encoded in base64

The first value in each line defines what type of entry it is:
* **0** - Layout options
* **1** - Top screen text (title and flipnote/letter count)
* **2** - Category, the ones in the drop-down menu where you select "most popular" and other sorting methods.
* **3** - Unknown, believed to be the button going to a html page utilizing the POST function further defined with [[Meta_tags|Meta tags]]
* **4** - Button/link with an icon or flipnote preview image

Following these "type" indicators are differing values:


#### Type 0: Layout options

Exactly how this section works is yet not fully known.
All the values stored in this entry are numbers
The first value following the type indicator is believed to set the button layout and the icon set available to buttons.

It has been seen as the following:
* 0 - Buttons form a list of up to 10 buttons. Has its own icon set. Used on index.ugo, the frontpage of Flipnote Hatena, but isn't what sets the top screen to 
* 1 - Buttons form a list. Has its own icon set.
* 2 - Buttons form large squares the size of flipnote previews in a grid. Unlimited amount of entires. Has its own icon set.
* 3 - Buttons form a list. Has its own icon set.
* 4 - Buttons form a list. Has its own icon set.
This value will be later referenced as the "Layout type".

Any following values are yet to be understood.


#### Type 1: Top screen text

Following the type indicator are 6 values:

| Value # | Type            | Description                                                       |
| :-----: |:---------------:|-------------------------------------------------------------------|
| 1       | number          | Unknown, always seen as 0                                         |
| 2       | string (base64) | The title                                                         |
| 3       | string (base64) | Sub title, left aligned                                           |
| 4       | string (base64) | Sub title, right aligned, sligtly larger than the one to the left |
| 5       | string (base64) | Don't remember                                                    |
| 6       | string (base64) | Small text at the bottom of the top screen                        |


#### Type 2: Category

An entry to the category drop-down-list available in Layout type 2.
The values following the type indicator:

| Value # | Type            | Description                                                       |
| :-----: |:---------------:|-------------------------------------------------------------------|
| 1       | URL             | Points to the UGO page for the category                           |
| 2       | string (base64) | Category name/label. It starts with a @, like "@All Flipnotes"    |
| 3       | number          | Whether it the selected category or not. 0 is False and 1 is True |


#### Type 3: POST (?)

Haven't bothered tampering with this one yet. Used as the "Post Flipnote" button when the Layout type is 2 pointing to a HTML page.


#### Type 4: Button

This is a labeled button with either a icon or bitmap image pointing to either a UGO page or [[PPM_Files|flipnote PPM]].
The number of values often differ, but these are always present:

| Value # | Type            | Description                                                                                                                                                          |
| :-----: |:---------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
! Value # | Type            | Description                                                                                                                                                          |
| 1       | URL             | Points to the UGO/PPM page                                                                                                                                           |
| 2       | number          | Icon index/trait. Values below 100 are accompanied with a file in section #2. Values from 100 and up are preexisting icons from the iconsets set by the Layout type. |
| 3       | string (base64) | Button label                                                                                                                                                         |


It's currently a bit messy... I'll probably finish documenting this later, but now I'm off to bed --pbsds
