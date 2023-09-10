# Jetson Main Class
`public` `class` `extends JFrame`
A bundle of Jetson utilities in the form of a file manager.
## Variables
### _JETSON_DIRECTORY_
`public` `static` `File`
### _JETSON_RESOURCE_FOLDER_
`public` `static` `File`
### _JETSON_TEMP_TXT_
`public` `static` `File`
### _JETSON_BLOAT_TXT_
`public` `static` `File`
### _JRL_
`public` `static` `final` `JetRL`
### _JETSON_ERRS_
`public` `static` `final` `String[]`
### _OS_NAME_
`public` `static` `final` `String`
### _IS_WINDOWS_
`public` `static` `final` `boolean`
### _IS_LINUX_
`public` `static` `final` `boolean`
### _IS_MAC_
`public` `static` `final` `boolean`
### _mouseX, mouseY_
`private` `int`
### _titleBar_
`private` `final` `JPanel`
### _titleLabel_
`private` `final` `JLabel`
### _titleLabelSuffix_
`private` `final` `JLabel`
### _JTextField_
`private` `final` `inputField`
### _JetsonList_
`private` `final` `JetsonList`
### _listPanel_
`private` `JPanel`
### _selectedFile_
`private` `File`
### _currentDirectory_
`private` `File`
### _oneDirectoryUp_
`private` `File`
### _monoFont_
`private` `final` `Font`
### _terminalFont_
`private` `final` `Font`

## Methods
### _Jetson()_
`public`
Creates a new Jetson() GUI with no commands initialized
### _initialize()_
`public` `static` `void`
Returns a new Jetson() with all commands initialized
### _listFiles(File[] directoryFiles)_
`public` `void`
Lists inputted files in listPanel
### _refreshList()_
`public` `void`
Refreshes listPanel
### _clearList()_
`public` `void`
Wipes listPanel of any listings
### _wipe()_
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
Returns parent directory of current directory
### _goOneDirectoryUp()_ 
`public` `void`
Goes one directory up in listPanel
### _verifyJetsonDirector()_
`public` `static` `void`
Verifies and checks if .jetson and all verified .jetson files exist. If any non-verified files are present, they are automatically deleted
### _getJetsonDirectory()_
`public` `static` `File`
Verifies all .jetson files then returns .jetson
### _getJetsonResourceFolder()_
`public` `static` `File`
Returns the Resource folder inside .jetson directory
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
### _corrupt(File file)_
Corrupts inputted file, if directory goes through it and corrupts all files in it all child directories

## Commands
### _clear_
Clears listPanel
### _up_
Goes one directory up
### _refresh_
Refreshes listPanel
### _open_
Opens selected file or folder externally, should be platform independent
### _read_
Reads selected file and writes its contents to Temp.txt in .jetson
### _delete_
Deletes selected file or folder
### _corrupt_
Corrupts selected file or folder
### _bloat_
Bloats selected file or folder. If selected is a folder it has to have some kind of contents for it to work
### _dummy_
Creates a dummy version of the selected folder and stores it in the Dummy directory in .jetson
### _minimize_
Minimizes Jetson
### _verify_
Verifies .jetson directroy
### _quit_
Exits out of Jetson

# ResourceLoader
`public` `abstract` `class`
## Variables
### _RESOURCE_FOLDER_
`public` `File`

## Methods
### _ResourceLoader(File resourceFolder)_
`public`
### _getResourceFolder()_
`public` `File`
Returns RESOURCE_FOLDER
### _getFile(String fileName)_
`public` `File`
Returns the file going by the inputted fileName in RESOURCE_FOLDER

# JetRL
`public` `class` `extends ResourceLoader`
## Variables
### _TITLE_BAR_COLOR_
_public_ _static_ _Color_
### _PRIMARY_BORDER_COLOR_
_public_ _static_ _Color_
### _SECONDARY_BORDER_COLOR_
_public_ _static_ _Color_
### _PRIMARY_BACKGROUND_COLOR_
_public_ _static_ _Color_
### _SECONDARY_BACKGROUND_COLOR_
_public_ _static_ _Color_
### _PRIMARY_TEXT_COLOR_
_public_ _static_ _Color_
### _SECONDARY_TEXT_COLOR_
_public_ _static_ _Color_
### _EDITOR_TEXT_COLOR_
_public_ _static_ _Color_
### _SCROLL_BAR_HOVER_COLOR_
_public_ _static_ _Color_

## Methods
### _JetRL(File resourceFolder)_
`public`
Does super(resourceFolder)
### _registerFont(File fontToRegister, float size)_
`public` `Font` `throws FontFormatException, IOException`
Registers inputted font file in the Local Graphics Environment and returns the registered version
### _createTerminalFont(int size)_
`public` `Font`
Registeres and returns a terminal font depending on the system, just for aesthetics
### _createTerminalFont()_
`public` `Font`
Returns createTerminalFont(12)
### _createMonoFont(float size)_
`public` `Font`
Returns JetBrainsMono font if on Windows; createTerminalFont() otherwise
### _createMonoFont()_
`public` `Font`
Returns createMonoFont(12)
### _getIcon(String, iconName, short iconSize, int imageScaling)_
Returns an icon from RESOURCE_FOLDER with the inputted iconName and all other parameters

# JetReader
`public` `class`
## Methods
### _readFile(File file)_
Reads and returns contents of inputted file

# JetSbGen
`public` `class`
## Methods
### _createDummy(File dir, File sandbox, File alwaysIgnore)_
`public` `static` `boolean`
Creates a dummy version of inputted dir and stores it as the file sandbox. Returns true if successful; false otherwise

# JetViewer
`public` `class`
## Methods
### _view(File file)_
`public` `static` `boolean`
System-independently views inputted file externally. Returns true, if successful; false otherwise

# JetWriter
`public` `class`
## Methods
### _write(File file, String data, boolean takeNewLineSyntax)_
`public` `static` `boolean`
Writes data to file. If takeNewLineSyntax is true: it will properly use \n for new lines; will ignore it otherwise. Returns true if it successfully wrote to the inputted file; false otherwise
### _write(File file, String data)_
Returns write(file, data, false)

# JetEraser
`public` `class`
## Methods
### _erase(File target)_
`public` `static` `boolean`
Does a sophisticated deletion of any directory or file inputted. Returns true, if successful; false otherwise