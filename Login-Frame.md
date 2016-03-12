# Login Frame

To use the LoginFrame framework, create a class extended of LoginFrame:

`
Code:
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
`