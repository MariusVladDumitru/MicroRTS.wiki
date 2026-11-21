An AST (iDSL object) can be saved and recovery using the methods `saveSerializable` and `recoverySerializable` from class **SerializableController**. All iDSL's objects are serializable and allow Java to serialize and save the solutions easily.  

### Saving an AST
line 1. `String path = System.getProperty("user.dir").concat("/logs2/");` <br>
line 2. `iDSL script1 = BuilderDSLTreeSingleton.getInstance().buildS1Grammar();` <br>
line 3. `SerializableController.saveSerializable(script1, "dsl_test_id_.ser", path);` <be>

### Recovering an AST - With JFileChooser
line 1.  `BuilderDSLTreeSingleton builder = BuilderDSLTreeSingleton.getInstance();` <br>
line 2.  `final JFileChooser fc = new JFileChooser();` <br>
line 3.  `fc.setCurrentDirectory(new File(System.getProperty("user.home")));` <br>
line 4.  `int result = fc.showOpenDialog(new JDialog());` <br>
line 5.  `if (result == JFileChooser.APPROVE_OPTION) {` <br>
line 6.  `...File selectedFile = fc.getSelectedFile();` <br>
line 7.  `...System.out.println("Selected file: " + selectedFile.getAbsolutePath());` <br>
line 8.  `...iDSL ast = SerializableController.recoverySerializable(selectedFile.getName(),` <br>
line 8.  `...............selectedFile.getAbsolutePath().replace(selectedFile.getName(),` <br>
line 8.  `...............""));` <br>
line 9.  `};` <br>