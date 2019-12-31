
# 1.2 RobotMap, OI and RobotHardware


A common occurrence in robot code is a file called RobotMap. This file contains constants use throughout the
robot. Such constants include motor controller port numbers, button mapping for certain robot functions. **NOTE** Many teams use RobotMap for keeping track of constants.

OI (Operator Interface) and Robot Hardware goes hand in hand with RobotMap, since they both serve similar purposes.The main purpose of OI (Operator Interface) is for all of your
inputs (such as joysticks) to go into OI and the main robot program will call functions from OI. 

RobotHardware is A class where you define all your robot hardware. (Ex: Motor controllers, solenoids, etc)  A simple setup will
look like this (syntax aside).

### **OI example**
~~~~
public class OI {

  // this class is were you setup your Human Interface Device

  public static XboxController Driver = new XboxController(RobotMap.DSDriver);
  public static XboxController Operator = new XboxController(RobotMap.DSOperator);

}
~~~~

### **RobotMap Example**

~~~~
public class RobotMap {

  // Define port numbers of Controllers Motor controllers etc for robot

  // Driver station usb ports
  public static int DSDriver = 1;
  public static int DSOperator = 2;

  // xbox controller sticks Aand buttons ids
  public static int LStickY = 0;
  public static int RStickX = 5;

  // Buttons for controller
  public static int Launch = 3;

  // Robot Drive train Motors ports
  public static int FrontL = 1;
  public static int FrontR = 2;
  public static int BackL = 3;
  public static int BackR = 4;

  // Usb ports on the Roborio
  public static int RIOCam = 0;
  public static int RIOLog = 1;
}
~~~~

### **RobotHardware Example 

~~~~
public class RobotHardware {

    // Creates Gyro for pid loop
    public static ADXRS450_Gyro gyro = new ADXRS450_Gyro();

    // Creates Motor Controller Objects For Robots Drive train

    Spark FrontR = new Spark(RobotMap.FrontR);
    Spark FrontL = new Spark(RobotMap.FrontL);

    PWMTalonSRX BackR = new PWMTalonSRX(RobotMap.BackR);
    PWMTalonSRX BackL = new PWMTalonSRX(RobotMap.BackL);

    // Creates SpeedController Group Objects For Drive Train

    SpeedControllerGroup Left = new SpeedControllerGroup(FrontL, BackL);
    SpeedControllerGroup Right = new SpeedControllerGroup(FrontR, BackR);

    // used to create Drive Train to drive robot

    public DifferentialDrive Drive = new DifferentialDrive(Left, Right);

}
~~~~

