The defaultCloseOperation is DO_NOTHING because if the user clicks the cross to close the window we want him to make sure he has saved the data, so when he does that this method is called:

    // In ñ.GUI
    private void formWindowClosing(java.awt.event.WindowEvent evt) {                                   
        if (Ñ.isModified()) ñm_Exit.doClick();
        else if (!Ñ.isModified()) System.exit(0);
    }

The method _Ñ.isModified()_ returns a boolean that signifies having done some modifications to the data. This boolean is false by default but it turns true as soon as the user clicks the "Edit" button, for example.

If the document has been modified we will programmatically perform a click over the Exit menu since that menu executes the method that will ask the user if he wants to save the data and so on.

If the document has not been modified no need to bother the user, we will exit.