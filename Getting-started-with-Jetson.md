# Jetson Main Class
A bundle of Jetson utilities in the form of a file manager.
## Variables

## Methods
### _Jetson()_
`public`
Creates a new JFrame with all Jetson UI, no commands initialized.
### _initialize()_
`public` `static` `void`
Returns a new Jetson() with all commands initialized.
### _listFiles(File[] directoryFiles)_
`public` `void`
Lists inputted files in listPanel
### _refreshList()_
`public` `void`
Refreshes listPanel
### _clearList()_
`public` `void`
Wipes listPanel of any listings.
### _Wipe()_
`public` `void`
Wipes Jetson() of all components
### _goToDirectory(File dir)_
`public` `boolean`
Updates listPanel with new inputted directory files
### _clearInputField()_
`public` `void`
As the name implies, it clears inputField
### _refreshList()_
`public` `void`
Refreshes listPanel
### _deselectAllItems()_
`public` `void`
Deselects all selected listings inside listPanel
### _updateTitle(String text)_
`public` `void`
Fully updates title of Jetson() everywhere with inputted string
### _refreshTitleLabel()_
`public` `void`
Refreshes titleLabel inside titleBar
### _updateScrollBar()_
`public` `void`
Updates custom Jetson scrollbar
### _close()_
`public` `void`
Closes Jetson() using the default close operator
### _getTitleBar()_
`public` `JPanel`
Returns titleBar
### _getTitleLabel()_
`public` `JLabel`
Returns titleLabel
### _getTitleLabelSuffix()_
`public` `JLabel`
Returns suffix for titleLabel (the label that shows your username or the selected file name)
### _getSelectedFile()_
`public` `File`
Returns selectedFile
### _getParentDirectory()_
Returns parent directory
### _goOneDirectoryUp()_ 
`public` `void`
Goes one directory up in listPanel
### _verifyJetsonDirector()_
`public` `static` `void`
Verifies and checks if .jetson and all verified .jetson files exist. If any non-verified files are present, they are automatically deleted
### _getJetsonDirectory()_
`public` `static` `File`
Verifies all .jetson files then returns .jetson
### _getJetsonTempTxt()_
`public` `static` `File`
Verifies all .jetson files then returns Temp.txt inside .jetson
### _getJetsonBloatTxt()_
`public` `static` `File`
Verifies all .jetson files then returns Bloat.txt inside .jetson
### _getJetsonDummyDirectory()_
`public` `static` `File`
Verifies all .jetson files then returns the Dummy directory (the directory where all directory duplicates are stored) inside .jetson
### _getListPanel()_
`public` `JPanel`
Returns listPanel
### _setListPanel(Component listPanel)_
`public` `void`
Sets listPanel to inputted component
### _getListScrollPane()_
`public` `JScrollPane`
Returns listScrollPane (containing listPanel)
### _getInputField()_
`public` `JTextField`
Returns inputField
### _setSelectedFile(File selectedFile)_
`public` `void`
Sets selectedFile to inputted file
### _setCurrentDirectory(File currentDirectory)_
`public` `void`
Sets currentDirectory to inputted file
## Commands