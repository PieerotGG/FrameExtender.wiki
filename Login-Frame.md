# Login Frame

To use the LoginFrame framework, create a class extended of LoginFrame:

'
                      public class YourClass extends LoginFrame {
    
        private String[] args;
    
        public YourClass(String[] args){
            this.args = args;
            create();
            setTitle("Your title");
            setLangs();
            setDimension(300D, 160D);
        }
    
        public void create(){
            this.show(this.args);
        }
    
        public void setTitle(String title){
            this.name = title;
        }
    
        public void setLangs(){
            this.choiceBox.getItems().addAll("Français", "English", "Espanol");
            this.choiceBox.setValue("Français");
        }
    
        public void setDimension(Double width, Double height){
            this.widht = width;
            this.height = height;
        }
    
        public static void main(String[] args){
            new YourClass(args);
        }
    
        @Override
        public void handle(ActionEvent event) {
            if(event.getSource() == this.loginButton){
                //ACTION WHEN CLICK ON LOGIN BUTTON
                String username = this.userJTextField.getText();
                String password = this.passwordField.getText();
            }else if(event.getSource() == this.regiserButton){
                //ACTION WHEN CLICK ON REGISTER BUTTON
            }else if(event.getSource() == this.choiceBox){
                //ACTION WHEN LANGUAGE IS CHANGED
                Object selectedValue = this.choiceBox.getValue();
            }
        }
    }
'

1. Call all the methods:
`public YourClass(String[] args){
        this.args = args;
        create();
        setTitle("Your title");
        setLangs();
        setDimension(300D, 160D);
    }
`

2. Create the frame:
`public void create(){
        this.show(this.args);
    }` 

3. Set the frame title:
`public void setTitle(String title){
        this.name = title;
    }`

4. Here you can set all langs possibility with the method addAll("Lang1", "Lang2", "Lang3") and set the default value:
`public void setLangs(){
        this.choiceBox.getItems().addAll("Français", "English", "Espanol");
        this.choiceBox.setValue("Français");
    }`

5. Frame size:
` public void setDimension(Double width, Double height){
        this.widht = width;
        this.height = height;
    }`

6. EventListener of actions:
`@Override
    public void handle(ActionEvent event) {
        if(event.getSource() == this.loginButton){
            //ACTION WHEN CLICK ON LOGIN BUTTON
            String username = this.userJTextField.getText();
            String password = this.passwordField.getText();
        }else if(event.getSource() == this.regiserButton){
            //ACTION WHEN CLICK ON REGISTER BUTTON
        }else if(event.getSource() == this.choiceBox){
            //ACTION WHEN LANGUAGE IS CHANGED
            Object selectedValue = this.choiceBox.getValue();
        }
    }` 