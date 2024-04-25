


### What is DSKit?

DSKit is a simple **Design System Kit**  for **iOS 15+ SwiftUI**, designed to help developers create simple, consistent and attractive user interfaces with ease. It includes essential view modifiers which ensure that all UI components follow a unified style guide. 

### Components and Layouts

DSKit offers a library of ready-to-use UI components and full-screen layouts that are designed to be easily integrated and customized within your projects. Each component and screen layout is fully adaptable, allowing you to tweak and refine them to perfectly fit the specific needs of your application. This accessibility accelerates the development process, enabling you to implement complex design solutions efficiently while maintaining a high standard of aesthetics and functionality.

<table>
<tr>
<td>
<a href="DSKitExplorer/Screens/HomeScreen3.swift">
<img src="Content/Screenshots/HomeScreen3.DSKit_light_screenshot_framed.png">
</a>
</td>
<td>
<a href="DSKitExplorer/Screens/ItemDetails2.swift">
<img src="Content/Screenshots/ItemDetails2.DSKit_light_screenshot_framed.png">
</a>
</td>
<td>
<a href="DSKitExplorer/Screens/Order1.swift">
<img src="Content/Screenshots/Order1.DSKit_light_screenshot_framed.png">
</a>
</td>
</tr>
</table>
<p align="center"><b>Note:</b> Click on images to see the source code or <a href="Content/ScreensGallery_DSKit_light.md">here</a> to see all available layouts</p>

### Appearances

DSKit includes a selection of ready-to-use appearances that support both light and dark modes, suitable for immediate integration into your projects. These appearances are fully customizable, allowing you to tweak and modify them according to your specific requirements. This flexibility ensures that you can maintain consistency across different themes while adapting to user preferences.
<table>
<tr>
<td>
  <a href="DSKitExplorer/Screens/ItemDetails3.swift">
    <img src="Content/Screenshots/ItemDetails3.Dark_light_screenshot_framed.png">
  </a>
  </td>
<td>
<a href="DSKitExplorer/Screens/ItemDetails3.swift">
<img src="Content/Screenshots/ItemDetails3.Peach_light_screenshot_framed.png">
</a>
</td>
<td>
<a href="DSKitExplorer/Screens/ItemDetails3.swift">
<img src="Content/Screenshots/ItemDetails3.Blue_light_screenshot_framed.png">
</a>
</td>
</tr>
</table>
<p align="center"><b>Note:</b> Click on images to see the source code or <a href="Content/ScreensGallery_DSKit_light.md">here</a> to see all available layouts</p>

### Play and Prototype

DSKit features an **DSKitExplorer** app where you can experiment and prototype your screen designs. Choose from a variety of pre-built layouts to modify and expand as needed. Easily toggle between light and dark modes to see your designs in different settings. This interactive platform is the simplest way to familiarize yourself with DSKit's components, understand their functionality, and learn how to effectively apply them in your projects.

![PlayAndPrototype](Content/Images/PlayAndPrototype.png)

## Get started 

To get started with DSKit, a design system toolkit for SwiftUI applications, you can integrate it into your projects using Swift Package Manager (SPM), which is Apple’s dependency manager for Swift projects. Below is a step-by-step guide on how to add DSKit to your project and begin using it to enhance your UI development.

### Step 1: Adding DSKit via Swift Package Manager (SPM)
To add DSKit to your project, follow these steps:

1. **Open your Xcode project**: Launch Xcode and open the project where you want to include DSKit.

2. **Add the package dependency**:
   - Go to `File` > `Swift Packages` > `Add Package Dependency...`
   - Enter the repository URL for DSKit (you'll need to obtain this from the DSKit GitHub repository or the provider).
   - Select the version of the package you wish to add. You can choose a specific release or the latest commit.
   - Xcode will download the package and ask which of your project's targets to add it to. Select the target where you want to use DSKit.

### Step 2: Importing DSKit
Once DSKit is added to your project, you can start using it by importing the package at the top of your Swift files where you want to use the design system components:

```swift
import DSKit
```

### Step 3: Using DSKit in Your Screens
To integrate DSKit components and modifiers into your SwiftUI views, simply use them like any other SwiftUI component or modifier. Here’s an example of how you might use DSKit:

```swift
import SwiftUI
import DSKit

struct ContentView: View {
    var body: some View {
        DSVStack {
            DSText("Welcome to DSKit")
                .dsPadding()
                .dsBackground(.primary)
            DSText("Design with ease")
                .dsPadding()
                .dsBackground(.secondary)
        }
        .dsPadding()
    }
}
```

In this example, `DSVStack`, `DSText`, and various modifiers like `dsPadding()` and `dsBackground()` are used. These components and modifiers are part of DSKit and help apply consistent styling and spacing as defined in your design system.
