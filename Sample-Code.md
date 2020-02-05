`
import java.lang.*;

public class Main
{

  public static String a = "HEllO";
  public static String b = "HEllOz";

  public static void main (String[]args)
  {
    method1 ();
  }


  public static void method1 ()
  {
    if (a.equals ("HEllO"))
      {
	System.out.println ("Hello World Method: 1");
	method2 ();
      }
      else
      System.out.println("Method 1 Failed......");
  }
  public static void method2 ()
  {
    if (b.equals ("HEllO"))
      {
	System.out.println ("Hello World Method: 2");
	method3 ();
      }
      else
      System.out.println("Method 2 Failed......");
  }
  public static void method3 ()
  {
    System.out.println ("Hello World Method: 3");
  }



}

`