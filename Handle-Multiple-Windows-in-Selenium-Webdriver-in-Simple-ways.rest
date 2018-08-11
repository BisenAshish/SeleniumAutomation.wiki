import java.util.Iterator;
import java.util.List;
import java.util.Set;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.annotations.Test;

public class WindowHandleDemo {

	@Test
	public void testWindowHandle() throws Exception {

		// driver setup and application launch
		System.setProperty("webdriver.chrome.driver",
				"E:\\Selenium\\BrowserDrivers\\chrome driver\\chromedriver_win32\\chromedriver.exe");
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
		driver.navigate().to("<APPLICATION URL>");

		// Login to application
		driver.findElement(By.id("displayUsername")).sendKeys("<USER NAME>");
		driver.findElement(By.id("displayPassword")).sendKeys("<PASSWORD>");
		driver.findElement(By.xpath(".//*[@class='buttons']//*[contains(text(), 'Sign In')]")).click();
		;

		// This will return the list of elements which having tagName "a"
		List<WebElement> links = driver.findElements(By.tagName("a"));

		// This will return the number of elements of tagName "a"
		int linksCount = links.size();
		System.out.println("Number of links in webpage Active Response page are: " + linksCount);

		/*
		 * This will return the tab name and when tab name match with the
		 * containmentTab, then we will perform the click action on containment
		 * tab.
		 */
		for (int i = 1; i < linksCount; i++) {
			String tabName = links.get(i).getText();
			// System.out.println("Link: "+i +" "+links.get(i).getText());

			// String containmentTab = "/SimMvc/service-desk";
			String containmentTab = "CONTAINMENT";
			if (tabName.equals(containmentTab)) {
				driver.findElement(By.linkText(containmentTab)).click();
				break;
			}
		}

		driver.findElement(By.xpath("//*[contains(text(), '10205')]")).click();

		driver.findElement(By.xpath("//*[@id='aler']")).click();
		driver.findElement(By.xpath("//*[@href='../viewAlerts?alertIDs=2370041']")).click();

		// This will return the parent window.
		String parentWindow = driver.getWindowHandle();

		// This will rerun the all the windows and we will store in Set of
		// String type.
		Set<String> windowNames = driver.getWindowHandles();

		// Now we will iterate using Iterator
		Iterator<String> I1 = windowNames.iterator();

		// Here we are using hasNext() of Iterator
		while (I1.hasNext()) {
			// Here next() will return second object of the Set of String type.
			String childWindow = I1.next();

			/// Here we will compare if parent window is not equal to child
			/// window then we will close child window
			if (!parentWindow.equals(childWindow)) {

				// Here we are using switchTo() method for switching same driver
				// to child window/tab.
				driver.switchTo().window(childWindow);
				System.out.println("Child Window Name: " + driver.switchTo().window(childWindow).getTitle());
				driver.close();
			}
		}

		// Here, again we are switching driver to parent window/tab.
		driver.switchTo().window(parentWindow);
		System.out.println("Parent Window Name: " + driver.switchTo().window(parentWindow).getTitle());
		driver.close();

	}
}
