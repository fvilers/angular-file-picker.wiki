# FilePickerModule
## FilePickerDirective

Transform an HTML element as a file picker. On click, a browser native file dialog opens and ask the user to select a file.

### Properties
#### @Input() accept: string
The types of files that the component can select.

#### @Input() multiple: boolean
Enable/disable the multiple files selection.

#### @Output() filePick: [PickedFile](#pickedfile)
Event emitted when a file is picked and read.

## PickedFile

A picked file after it has been read by the browser.

### Properties
#### lastModifiedDate: Date
Returns the last modified time of the file, in millisecond since the UNIX epoch (January 1st, 1970 at Midnight).

#### name: string
Returns the name of the file referenced by the File object.

#### size: number
Returns the size of the file.

#### type: string
Returns the MIME type of the file.

#### dataURL: string
Returns a data: URL representing the file's data.
