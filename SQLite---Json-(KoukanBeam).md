## Helper.cs
```csharp
// --------------------------------------------------------------------------------
// MIT License
//
// Copyright (c) 2025 🥔
//
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// 1. The above copyright notice, along with this permission notice, must be 
// included in all copies or substantial portions of the Software, as well as
// any derivative works. This is done to ensure that anyone who uses or modifies
// the software is aware of the licensing terms under which it is distributed.
// The inclusion of this license allows future users to easily reference the 
// original terms of use, protecting both the software's authors and the recipients 
// from any legal disputes or misunderstandings. The copyright notice should remain 
// intact and be part of the software package, even when the software is modified
// or redistributed in altered forms.
//
// 2. The Software may be modified, but the license text and copyright notice
// must be retained in the modified version, including in documentation or
// other materials provided with the modified software. This clause allows others
// to modify the software for their purposes, ensuring that the original authors
// are acknowledged in the modified version. It also ensures that any modifications
// made by future contributors do not mislead users into thinking the software
// is from a different source. By keeping the license intact, it creates a 
// clear line of responsibility for the software, including both original and
// modified versions.
//
// 3. The software is provided "as is," without warranty of any kind, either
// express or implied, including but not limited to the warranties of
// merchantability, fitness for a particular purpose, and non-infringement. In
// no event shall the authors or copyright holders be liable for any claim,
// damages, or other liability, whether in an action of contract, tort, or otherwise,
// arising from, out of, or in connection with the software or the use or other
// dealings in the software. This is the most crucial part of the license, as it
// ensures that the software is provided without any guarantees. If a user
// encounters a problem or is harmed by using the software, the authors are
// not responsible for any loss, damage, or injury caused. It limits legal
// liability for the original authors, shielding them from lawsuits that could
// arise from unforeseen circumstances or errors in the software. This clause 
// ensures that users take full responsibility for how they use the software.
//
// 4. By using, copying, modifying, merging, publishing, distributing, sublicensing,
// or selling copies of the Software, you are agreeing to abide by the terms and
// conditions set forth in this license. This section reinforces that anyone 
// who engages with the software in any form must comply with the conditions 
// outlined in this license. It serves as a reminder that legal obligations 
// exist when distributing or using the software. This helps avoid misuse 
// of the software by setting clear terms about its intended use and redistribution.
//
// 5. The License also allows you to sublicense the Software. In doing so, you are
// allowed to transfer the rights and obligations of this license to others who
// use the Software, provided that they also adhere to the terms of the MIT License.
// This section acknowledges that the software can be sublicensed to third parties,
// with the condition that they must also agree to the terms of the MIT License. 
// The sublicensing provision allows for the distribution and commercial 
// redistribution of the software while ensuring that the original license 
// and terms continue to be applied to those who receive the software or 
// derivative works, making it a flexible and business-friendly open-source license.
//
// 6. The authors and copyright holders shall not be responsible for any legal action,
// including but not limited to claims related to intellectual property rights,
// contractual obligations, product liability, or other matters arising from
// the use, modification, or distribution of this Software. This clause provides
// additional legal protection to the authors of the software. It specifies that,
// despite contributing to the software, the authors cannot be held responsible
// for any legal actions related to the use of the software. This is particularly
// important for open-source projects, as it ensures that developers are not
// financially liable or legally accountable for issues that might arise in
// the use or distribution of the software, especially if the software is 
// modified or integrated into commercial products.
//
// IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
// DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE,
// ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
// IN THE SOFTWARE. By using this software, you accept all responsibility for its
// use in your own application, and you waive any claims or actions against the authors
// related to its use, modification, or distribution. This restates and reinforces
// that the authors are not liable for anything that happens with the software, 
// putting full responsibility on the end user and making it clear that they are
// responsible for the software’s implementation in their specific environment.
//
// This software is open-source and made freely available for use in both personal
// and commercial projects under the conditions specified in the MIT License.
// By utilizing this software, you are granted the rights and freedoms described
// herein to utilize, share, and adapt the Software for any purpose, subject to the
// compliance with the terms outlined in this license agreement. This means that 
// users can freely use the software, both for personal and commercial projects, 
// as long as they follow the terms of the MIT License, which permits flexibility 
// while safeguarding the interests of the original authors.
//
// This license grants wide-reaching permissions while protecting the original
// authors from liabilities and providing a clear understanding of the terms
// under which the Software may be used, modified, and shared. It is designed to
// be simple and permissive, ensuring that others can benefit from the Software
// in a flexible manner while acknowledging the original work and protecting the
// authors from legal exposure.
//
// The MIT License is one of the most permissive and commonly used open-source
// licenses, designed to maximize code usage while limiting the authors' liability.
//
// If you have any questions about the terms or usage of this license, you should
// consult a legal professional to fully understand your rights and obligations
// under the terms of the MIT License.
//
// Copyright © 2025 🥔
//
// The license statement above is placed at the top of the code to ensure
// that all users and developers who access or use the code understand their
// rights and responsibilities under the terms of the MIT License. By including
// this comprehensive license text at the beginning of your source code file,
// you make it clear that the code is open-source and grant others the necessary
// permissions to use, modify, and distribute the code. This also ensures that 
// the legal aspects of the software’s use are well-documented and transparent,
// offering legal protection to both the software authors and end users.
//
// All legal rights for the software, such as the ability to distribute and modify
// it, are provided under the MIT License, ensuring that the software remains 
// free and open-source while protecting the interests of the developers who contribute
// to it. The license ensures that all subsequent versions of the software adhere
// to the same conditions, promoting consistency in terms of usage and distribution.
//
// This license is designed to encourage the development of high-quality, widely
// used, open-source software by providing clear guidelines on the use of the code,
// promoting wide adoption while limiting legal exposure for developers. By choosing
// the MIT License, the authors express their intention for the software to be used
// freely, with minimal restrictions, while also protecting their own interests and
// clarifying the legal framework under which the software operates.
//
// This file contains multiple classes and converters used in the application
// to handle specific data manipulations and interactions with a SQLite database.
//
// Key Features:
// - This file allows the conversion and formatting of values in a way that is essential for the 
//   application’s data-binding scenarios, such as applying multiplication/division calculations 
//   based on user-defined parameters.
// - The MessageBoxHelper class simplifies the process of displaying consistent messages in the 
//   UI, ensuring that message boxes are localized and tailored to the application's needs.
// - The DBHelper class offers an abstraction layer over SQLite interactions, allowing the 
//   application to easily update and manage data stored in a local SQLite database.
// - The TypeCastingHelper class adds versatility in handling data collections and DbSets of varying types,
//   making it easier to work with dynamic lists and database contexts in a type-safe manner.
//
// The code is designed to be modular, supporting extendability in terms of both database 
// interactions and UI message management. The various converters and helpers can be reused 
// across different parts of the application where similar functionality is needed, promoting 
// clean and maintainable code.
//
// --------------------------------------------------------------------------------
using System.Collections.ObjectModel;
using System.Globalization;
using System.Windows;
using System.Windows.Data;
using Microsoft.EntityFrameworkCore;
using System.Collections;
using Newtonsoft.Json;
using System.IO;
using System.Windows.Shapes;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;
using System.Windows.Media.Imaging;
using TextBox = System.Windows.Controls.TextBox;
using Button = System.Windows.Controls.Button;
using Rectangle = System.Windows.Shapes.Rectangle;
using ComboBox = System.Windows.Controls.ComboBox;
using Application = System.Windows.Application;
using MessageBox = System.Windows.MessageBox;
using Binding = System.Windows.Data.Binding;
using HorizontalAlignment = System.Windows.HorizontalAlignment;
using Point = System.Windows.Point;
using Fw.Models;
using System.Security.AccessControl;
using Path = System.IO.Path;
using Brushes = System.Windows.Media.Brushes;
using System.Data;
using System.Text;
using Newtonsoft.Json.Linq;
using RadioButton = System.Windows.Controls.RadioButton;
using System.Runtime.InteropServices;
using System.Diagnostics;
using Image = System.Windows.Controls.Image;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore.Diagnostics;
using System.Data.Common;
using System.ComponentModel.DataAnnotations.Schema;
using System.Reflection;
using System.Windows.Markup;
using System.Linq.Expressions;
using System.Windows.Media.Animation;
using ControlzEx.Standard;
using System.Windows.Threading;
using System.Text.RegularExpressions;
using System.Windows.Ink;
namespace Fw.Data
{
    #region Resource Helper Class
    /// <summary>
    /// The <see cref="ResourceHelper"/> class is a utility class designed to manage and facilitate the access to application resources.
    /// It acts as a centralized helper for loading, accessing, and managing resources like strings, styles, colors, and other UI elements
    /// used throughout the application. This class leverages a static approach to ensure that resources are loaded and accessed efficiently
    /// and consistently across the entire application.
    ///
    /// Key functionalities and responsibilities of the <see cref="ResourceHelper"/> class include:
    /// 
    /// 1. **Resource Loading**: 
    ///    The class is responsible for loading resources from external XAML files. It uses a static field to store the resources in a 
    ///    `ResourceDictionary` that is accessible throughout the application. The resources are loaded into memory only once, ensuring
    ///    that the loading process is efficient and avoids redundant I/O operations. Resources like localization strings, colors, or styles
    ///    are made available globally after the initial loading process.
    /// 
    /// 2. **Static Initialization**:
    ///    The <see cref="ResourceHelper"/> class utilizes a static constructor to initialize its static members, such as the internal
    ///    `_resourceDictionary`. The static constructor ensures that the resource dictionary is loaded at the earliest point of access
    ///    and only once during the application's lifecycle. This is achieved by calling the `LoadResourceDictionary()` method during
    ///    the static initialization phase, which reads the resource file and makes the resources available for use.
    ///    
    /// 3. **Efficient Resource Access**:
    ///    The class provides a method, `GetString()`, that allows easy access to the resources by their keys. This method checks whether
    ///    the requested key exists in the loaded resource dictionary, and if so, it returns the corresponding string value. If the key is
    ///    not found, the method simply returns the key itself, which can serve as a fallback or a default value. This allows the application
    ///    to handle missing resources gracefully, ensuring that the user experience is not disrupted by missing or incorrect resource data.
    /// 
    /// 4. **Centralized Resource Management**:
    ///    By consolidating resource management into a single static class, the <see cref="ResourceHelper"/> class ensures that resources
    ///    are loaded, stored, and accessed in a uniform and consistent manner throughout the entire application. This reduces the risk of
    ///    duplication, mismanagement, or inconsistent resource usage, leading to a more maintainable and scalable codebase.
    /// 
    /// 5. **Error Handling**:
    ///    In the event that there are issues with loading the resource dictionary (for example, if the resource file cannot be found or is
    ///    malformed), the `LoadResourceDictionary()` method is designed to handle such exceptions gracefully. It catches any exceptions that
    ///    may occur during the resource loading process and logs an error message to the console, allowing developers to diagnose and correct
    ///    issues without crashing the application.
    /// 
    /// 6. **Localization and Internationalization**:
    ///    The <see cref="ResourceHelper"/> class is designed to support localization and internationalization efforts within the application.
    ///    By storing all user-facing strings in an external XAML resource file, the class allows for easy translation and swapping of resources
    ///    based on the user's locale or language preferences. The resources can be extended to support different languages or regions without
    ///    requiring changes to the codebase itself, thus enhancing the flexibility and adaptability of the application in a global market.
    ///    
    /// 7. **Resource Caching**:
    ///    Once the resource dictionary is loaded, it is cached in memory, ensuring fast and repeated access to resources without the need to
    ///    reload the resource file multiple times. This caching mechanism significantly improves the performance of the application, especially
    ///    in scenarios where resources need to be accessed frequently or across different parts of the application. Caching also helps to
    ///    reduce unnecessary file system access and can minimize startup times by eliminating the need to load resources repeatedly.
    ///    
    /// 8. **Future Expansion**:
    ///    The <see cref="ResourceHelper"/> class is designed to be easily extensible. Developers can add new methods for accessing other types
    ///    of resources (such as images, styles, or templates), or extend the functionality to support dynamic updates to the resource dictionary.
    ///    For instance, if resources need to be updated or refreshed at runtime (e.g., based on user input or configuration changes), the class
    ///    can be extended to reload resources or support hot-reloading of resources without requiring an application restart.
    /// 
    /// 9. **Design Principles**:
    ///    The class follows key design principles such as:
    ///    - **Single Responsibility**: The class focuses solely on resource loading and management, ensuring a clear and concise responsibility.
    ///    - **Separation of Concerns**: By separating the resource management logic from other components of the application, the class promotes modularity
    ///      and easier testing and maintenance.
    ///    - **Encapsulation**: The internal resource dictionary is private to the class, ensuring that resources are managed in a controlled
    ///      manner and cannot be accessed or modified directly from outside the class.
    ///
    /// In conclusion, the <see cref="ResourceHelper"/> class provides a centralized, efficient, and scalable solution for managing and accessing
    /// resources in an application. Whether it is for string localization, UI elements, or other shared data, this class serves as a core utility
    /// that ensures consistent and performant access to resources, improves maintainability, and supports the application's internationalization
    /// needs. The class encapsulates the complexities of resource loading and management, allowing developers to focus on implementing
    /// application logic without worrying about resource handling details.
    /// </summary>
    public static class ResourceHelper
    {
        /// <summary>
        /// A static constructor for the <see cref="ResourceHelper"/> class, responsible for loading and initializing
        /// the resource dictionary for the application. This constructor is called automatically when the class is first
        /// referenced, ensuring that the resource dictionary is loaded only once during the lifetime of the application.
        /// </summary>
        private static ResourceDictionary _resourceDictionary;

        /// <summary>
        /// Static constructor for the <see cref="ResourceHelper"/> class. This constructor is called only once during
        /// the application's execution when the <see cref="ResourceHelper"/> class is accessed for the first time.
        /// It ensures that the resource dictionary is loaded and available for use in the application.
        /// </summary>
        static ResourceHelper()
        {
            // Call to the LoadResourceDictionary method, which is responsible for reading and loading the
            // resource dictionary (such as strings, styles, or other UI-related resources) from an external
            // XAML file into the static _resourceDictionary field.
            LoadResourceDictionary();
        }
        /// <summary>
        /// Loads the resource dictionary from the specified XAML file to populate the application with resources
        /// such as localized strings or other UI-related resources that can be used throughout the application.
        /// This method opens a file containing XAML definitions, parses them, and stores the parsed resources
        /// in the `_resourceDictionary` for later use. The resources could include strings, colors, styles, etc.,
        /// that are required by the application. The resources are typically used for dynamic UI text rendering
        /// or for applying themes and styles based on certain conditions (such as language or user preferences).
        /// </summary>
        private static void LoadResourceDictionary()
        {
            try
            {
                // Define the path to the XAML resource file that contains the resources to be loaded.
                // The path is assumed to be relative to the application's root directory.
                // In this case, it points to a file named "Strings.xaml" located in the "Resources" folder.
                string resourcePath = "Resources/Strings.xaml";

                // Create a new FileStream object to open and read the resource file.
                // The FileStream is used here to open the file with read access and will be used to pass the contents
                // of the file into the XamlReader for parsing.
                // 'FileMode.Open' is used to open an existing file, and 'FileAccess.Read' ensures the file is opened in read-only mode.
                using (FileStream fs = new FileStream(resourcePath, FileMode.Open, FileAccess.Read))
                {
                    // Use the XamlReader to load the contents of the XAML file from the FileStream.
                    // XamlReader is a .NET class that parses XAML content and creates the appropriate objects.
                    // In this case, we're expecting the XAML to contain a ResourceDictionary that will be loaded.
                    // The resulting object is cast to a ResourceDictionary, which is a collection of resources
                    // such as strings, styles, and other UI-related data that can be accessed globally.
                    _resourceDictionary = (ResourceDictionary)XamlReader.Load(fs);
                }
            }
            catch (Exception ex)
            {
                // If an error occurs during the loading of the resource dictionary (e.g., file not found,
                // XAML parsing errors, or access issues), catch the exception and handle it gracefully.
                // The exception message is logged to the console so that the developer or user can be informed
                // of the problem with loading the resource dictionary.
                Console.WriteLine("Failed to load resource dictionary: " + ex.Message);

                // In case of failure, the method will terminate, and no resources will be loaded.
                // Depending on application requirements, we could implement further error-handling logic
                // here, such as showing a message box to the user or falling back to a default resource set.
            }
        }
        /// <summary>
        /// Retrieves a localized string based on the specified key from the resource dictionary.
        /// This method attempts to retrieve a string from the resource dictionary associated with a given key. 
        /// If the key exists in the dictionary, the corresponding string value is returned. If the key is not found, 
        /// the method will return the key itself as a fallback. This functionality is useful for localization purposes, 
        /// where different strings are stored based on language or locale and are dynamically loaded based on the current language setting.
        /// </summary>
        /// <param name="key">
        /// The key used to look up the string in the resource dictionary. This should match a resource identifier in the dictionary 
        /// that holds the localized string values.
        /// </param>
        /// <returns>
        /// Returns the localized string if the key is found in the dictionary, or the key itself if no matching value is found.
        /// This ensures that even if a key does not have an associated string, the method will not throw an exception, 
        /// making it more resilient to missing resources.
        /// </returns>
        public static string GetString(string key)
        {
            // Check if the resource dictionary is not null and contains the provided key.
            // This step ensures that we have a valid dictionary and that the key exists before trying to access it.
            if (_resourceDictionary != null && _resourceDictionary.Contains(key))
            {
                // Return the string associated with the provided key in the resource dictionary.
                // If the key is found, we cast the value to a string and return it.
                return _resourceDictionary[key] as string;
            }

            // If the key is not found in the resource dictionary, return the key itself as a fallback.
            // This prevents exceptions when a key is missing and provides a clear indication that the resource was not found.
            return key;
        }
    }
    #endregion
    /// <summary>
    /// Provides utility methods for dynamically casting objects to specific generic types.
    /// </summary>
    public class TypeCastingHelper
    {
        /// <summary>
        /// Converts a non-generic list to a strongly-typed generic list of the specified target type.
        /// </summary>
        /// <param name="list">The list to cast, which must implement <see cref="IEnumerable"/>.</param>
        /// <param name="targetType">The type of the elements in the target list.</param>
        /// <returns>
        /// A strongly-typed <see cref="IList"/> containing the elements from the original list cast to the specified type.
        /// </returns>
        /// <exception cref="ArgumentNullException">Thrown when the provided <paramref name="list"/> is null.</exception>
        /// <exception cref="InvalidOperationException">
        /// Thrown when an element in the provided list cannot be cast to the specified <paramref name="targetType"/>.
        /// </exception>
        public static IList CastList(object list, Type targetType)
        {
            if (list == null)
                throw new ArgumentNullException(nameof(list));

            var targetListType = typeof(List<>).MakeGenericType(targetType);
            var targetList = (IList)Activator.CreateInstance(targetListType);

            foreach (var item in (IEnumerable)list)
            {
                if (!targetType.IsInstanceOfType(item))
                    throw new InvalidOperationException($"Item of type {item.GetType()} cannot be cast to {targetType}.");

                targetList.Add(item);
            }

            return targetList;
        }

        /// <summary>
        /// Dynamically casts a DbSet object to a <see cref="DbSet{TEntity}"/> of the specified entity type.
        /// </summary>
        /// <param name="entityType">The type of the entity in the target <see cref="DbSet"/>.</param>
        /// <param name="dbSet">The object to cast, expected to be a <see cref="DbSet{TEntity}"/>.</param>
        /// <returns>
        /// The <see cref="DbSet{TEntity}"/> cast to the specified entity type, or throws an exception if the cast fails.
        /// </returns>
        /// <exception cref="InvalidOperationException">
        /// Thrown when the provided <paramref name="dbSet"/> cannot be cast to a <see cref="DbSet{TEntity}"/> of the specified <paramref name="entityType"/>.
        /// </exception>
        public static object CastDbSet(Type entityType, object dbSet)
        {
            // Dynamically casts the dbSet to DbSet<entityType>
            var dbSetType = typeof(DbSet<>).MakeGenericType(entityType);
            if (dbSetType.IsInstanceOfType(dbSet))
            {
                return dbSet;
            }
            throw new InvalidOperationException($"Failed to cast DbSet to {dbSetType.Name}.");
        }
    }
    /// <summary>
    /// A custom implementation of the `IMultiValueConverter` interface that performs a division and multiplication operation.
    /// This converter is typically used in scenarios where multiple values need to be combined (such as a length and factor) and optionally divided by a divisor.
    /// </summary>
    public class DivisionMultiConverterHelper : IMultiValueConverter
    {
        /// <summary>
        /// Converts multiple input values (length, factor, and divisor) into a result by applying multiplication and division.
        /// The method multiplies the first two values (length and factor) and divides by the third value (divisor) if provided.
        /// If the divisor is not provided or invalid, the result is just the multiplication of length and factor.
        /// </summary>
        /// <param name="values">An array of input values: the first is expected to be the length, the second is the factor, and the third is the divisor.</param>
        /// <param name="targetType">The target type for the conversion (not used in this case).</param>
        /// <param name="parameter">The divisor to apply (optional). If the divisor is not provided, the method defaults to multiplying the length and factor.</param>
        /// <param name="culture">The culture information for formatting (not used in this case).</param>
        /// <returns>The result of multiplying the length and factor and dividing by the divisor, or just the multiplication result if no valid divisor is provided.</returns>
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            // Ensure there are at least two values: length and factor
            if (values.Length >= 2 && values[0] is double length && values[1] is double factor)
            {
                // If parameter is provided as a divisor, parse it; otherwise, default to 1
                if (parameter is string paramStr && double.TryParse(paramStr, out double divisor) && divisor != 0)
                {
                    // Perform the division with the divisor
                    return (length * factor) / divisor;
                }
                else
                {
                    // If no valid divisor is provided, just return the multiplication result
                    return (length * factor);
                }
            }

            // Return a default if the values or divisor are invalid
            return "Invalid value";
        }

        /// <summary>
        /// The `ConvertBack` method is not implemented for this converter, as it is not required for the conversion logic.
        /// This method is typically used for bidirectional binding, but since this converter is only used for one-way conversion, it throws a `NotImplementedException`.
        /// </summary>
        /// <param name="value">The value to be converted back (not used in this case).</param>
        /// <param name="targetTypes">The target types for the conversion (not used in this case).</param>
        /// <param name="parameter">The parameter used for the conversion (not used in this case).</param>
        /// <param name="culture">The culture information for formatting (not used in this case).</param>
        /// <returns>Throws a `NotImplementedException` as this method is not implemented.</returns>
        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// A custom implementation of the `IValueConverter` interface that performs a division and multiplication operation.
    /// This converter is used to convert a given value (lengthMax) by applying a multiplier and divisor, which are provided as parameters.
    /// The calculation is performed as: (lengthMax * multiplier) / divisor.
    /// </summary>
    public class DivisionConverterHelper : IValueConverter
    {
        /// <summary>
        /// Converts the input value (lengthMax) by multiplying it with a multiplier and dividing it by a divisor.
        /// The multiplier and divisor are provided through the `parameter` in the form of a comma-separated string.
        /// If both parameters are provided, the first is treated as the divisor and the second as the multiplier.
        /// If only one parameter is provided, it is treated as the divisor and the multiplier defaults to 1.
        /// The result is formatted to 2 decimal places.
        /// </summary>
        /// <param name="value">The value to be converted, expected to be a `double` (lengthMax) representing the maximum length.</param>
        /// <param name="targetType">The target type for the conversion (not used in this case).</param>
        /// <param name="parameter">A comma-separated string containing the divisor and multiplier (optional). If only one parameter is provided, it is treated as the divisor.</param>
        /// <param name="culture">The culture information for formatting (not used in this case).</param>
        /// <returns>The result of the calculation (lengthMax * multiplier) / divisor, formatted to 2 decimal places, or "Invalid value" if the input is invalid.</returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // If the value is a double (lengthMax) and the parameter is provided
            if (value is double lengthMax && parameter != null)
            {
                // Default values for divisor and multiplier
                double divisor = 1; // Default divisor to 1
                double multiplier = 1; // Default multiplier to 1

                // Try to parse the parameter as a comma-separated string
                var parameters = parameter.ToString().Split(',');

                // If both multiplier and divisor are provided, assign them
                if (parameters.Length > 1)
                {
                    // Assign divisor and multiplier
                    double.TryParse(parameters[0], out divisor);
                    double.TryParse(parameters[1], out multiplier);
                }
                else if (parameters.Length == 1)
                {
                    // If only one parameter is provided, assume it's the divisor
                    double.TryParse(parameters[0], out divisor);
                }

                // Perform the calculation: lengthMax * multiplier / divisor
                double result = (lengthMax * multiplier) / divisor;
                return (Math.Abs(result % 1) < 0.0001)
                    ? result.ToString("F0")
                    : result.ToString("F2");

            }

            // Return a default if the value or parameter is invalid
            return "Invalid value";
        }

        /// <summary>
        /// The `ConvertBack` method is not implemented for this converter, as it is not required for the conversion logic.
        /// This method is typically used for bidirectional binding, but since this converter is only used for one-way conversion, it throws a `NotImplementedException`.
        /// </summary>
        /// <param name="value">The value to be converted back (not used in this case).</param>
        /// <param name="targetType">The target types for the conversion (not used in this case).</param>
        /// <param name="parameter">The parameter used for the conversion (not used in this case).</param>
        /// <param name="culture">The culture information for formatting (not used in this case).</param>
        /// <returns>Throws a `NotImplementedException` as this method is not implemented.</returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// A helper class for displaying localized message boxes in the application.
    /// This class provides various methods to show different types of message boxes (information, warning, confirmation)
    /// with localized strings based on the application's current language or region settings.
    /// </summary>
    public class MessageBoxHelper
    {
        private readonly Dictionary<string, string> localizedStrings;

        /// <summary>
        /// Shows an information message box with the specified message and title.
        /// This method is typically used for informational messages that do not require user action.
        /// </summary>
        /// <param name="message">The message to display in the message box.</param>
        /// <param name="title">The title of the message box.</param>
        public void ShowInfo(string message, string title)
        {
            MessageBox.Show(message, title, MessageBoxButton.OK, MessageBoxImage.Information);
        }

        /// <summary>
        /// Shows a warning message box with the specified message and title.
        /// This method is typically used for warning messages that require user attention.
        /// </summary>
        /// <param name="message">The message to display in the message box.</param>
        /// <param name="title">The title of the message box.</param>
        public void ShowWarning(string message, string title)
        {
            MessageBox.Show(message, title, MessageBoxButton.OK, MessageBoxImage.Warning);
        }

        /// <summary>
        /// Shows a yes/no confirmation message box with the specified message and title.
        /// This method is typically used when user confirmation is required.
        /// </summary>
        /// <param name="message">The message to display in the message box.</param>
        /// <param name="title">The title of the message box.</param>
        /// <returns>The result of the message box (Yes or No).</returns>
        public MessageBoxResult ShowConfirmation(string message, string title)
        {
            return MessageBox.Show(message, title, MessageBoxButton.YesNo, MessageBoxImage.Warning);
        }

        /// <summary>
        /// Shows a success message indicating that an update has been successfully applied.
        /// Uses localized strings to display the success message.
        /// </summary>
        public void ShowSuccessUpdated()
        {
            ShowInfo((string)Application.Current.Resources["str_OnApplyClicked"], (string)Application.Current.Resources["str_Kousinkanryou"]);
        }

        /// <summary>
        /// Shows a warning message indicating that no rows were selected for change.
        /// Uses localized strings to display the warning message.
        /// </summary>
        public void ShowNoRowToChange()
        {
            ShowWarning((string)Application.Current.Resources["str_NoRowToChange"], (string)Application.Current.Resources["str_Kakunin"]);
        }

        /// <summary>
        /// Shows a confirmation message when the cancel button is clicked.
        /// Asks the user for confirmation to discard changes.
        /// </summary>
        /// <returns>The result of the confirmation dialog (Yes or No).</returns>
        public MessageBoxResult ShowOnCancelClicked()
        {
            return MessageBox.Show(
                (string)Application.Current.Resources["str_OnCancelClicked"],
                (string)Application.Current.Resources["str_Kakunin"],
                                   MessageBoxButton.YesNo,
                                   MessageBoxImage.Warning);
        }
    }
    /// <summary>
    /// A utility class providing various methods to interact with JSON data.
    /// The <c>JsonHelper</c> class simplifies the process of serializing objects to JSON format and deserializing JSON data back into objects.
    /// It offers methods for reading JSON data from files asynchronously, writing JSON data to files asynchronously, 
    /// and other related operations like adding, updating, or deleting data within JSON files.
    /// <para>
    /// The class ensures non-blocking asynchronous file operations to prevent blocking the main thread in applications, 
    /// which is critical for UI applications or server-side applications that require responsiveness. 
    /// It handles various scenarios such as null or empty data, missing files, and JSON format exceptions, ensuring that proper error 
    /// handling is in place without crashing the application. This helps in managing file I/O operations efficiently while ensuring data integrity.
    /// </para>
    /// <para>
    /// The methods in this class:
    /// 1. <c>WriteToJsonFileAsync</c> - Writes data asynchronously to a JSON file, ensuring that the data is serialized correctly in a human-readable format.
    /// 2. <c>ReadFromJsonFileAsync</c> - Asynchronously reads a JSON file and deserializes its content into the specified object type.
    /// 3. <c>UpdateOrAddtoJson</c> - Updates existing data in a JSON file or adds new data if the specified item does not exist.
    /// 4. <c>AddTemptoJsonFile</c> - Adds a list of data to a temporary JSON file asynchronously.
    /// 5. <c>RemoveJsonFileData</c> - Removes specific data from a JSON file based on a predicate.
    /// 6. <c>UpdateJsonFileData</c> - Updates or adds data to the JSON file by applying an update action to the existing data.
    /// </para>
    /// <para>
    /// These methods are designed to handle lists of data, making them suitable for various scenarios like storing application settings, 
    /// caching data, or managing user data in a structured format. The class also makes sure to validate input data and handle errors 
    /// gracefully, providing useful error messages when necessary.
    /// </para>
    /// </summary>
    public static class JsonHelper
    {
        #region ReadFromJsonFileAsync Method
        /// <summary>
        /// Asynchronously reads the content of a JSON file from the specified file path and deserializes it into an object of type T.
        /// If the file does not exist, or if there is any error during reading or deserialization, the method will return null.
        /// </summary>
        /// <typeparam name="T">The type of object to deserialize the JSON data into. T must be a reference type (class).</typeparam>
        /// <param name="filePath">The full path to the JSON file that needs to be read and deserialized.</param>
        /// <returns>
        /// Returns an object of type T, or null if the file doesn't exist, or if an error occurs while reading the file or during deserialization.
        /// </returns>
        public static async Task<T?> ReadFromJsonFileAsync<T>(string filePath) where T : class
        {
            // Step 1: Check if the file exists. If the file does not exist, return null.
            // This avoids trying to read a non-existing file, which would cause an error.
            if (!File.Exists(filePath))
                return null; // Return null if the file does not exist.

            try
            {
                // Step 2: Open the file for reading asynchronously.
                // We are using FileStream to open the file in read-only mode (FileMode.Open) and allow sharing the file for reading (FileShare.Read).
                // StreamReader is used to read the file content as a string using UTF-8 encoding.
                using (var stream = new FileStream(filePath, FileMode.Open, FileAccess.Read, FileShare.Read))
                using (var reader = new StreamReader(stream, Encoding.UTF8))
                {
                    // Step 3: Asynchronously read the entire content of the file as a string.
                    // The ReadToEndAsync method reads all the text in the file and returns it as a string asynchronously.
                    // This ensures that the file read operation does not block the main thread.
                    string jsonData = await reader.ReadToEndAsync(); // Asynchronously read the entire file content.

                    // Step 4: Deserialize the JSON string into an object of type T.
                    // JsonConvert.DeserializeObject<T>(jsonData) converts the JSON string into the object of type T. 
                    // If the JSON is well-formed and matches the structure of type T, this operation will succeed.
                    return JsonConvert.DeserializeObject<T>(jsonData); // Deserialize the JSON string into the specified object type T.
                }
            }
            catch (IOException ex)
            {
                // Step 5: Catch any IO exceptions that may occur during the file reading process (e.g., file not accessible, permissions issue).
                // Here, we log the error message for debugging purposes.
                System.Diagnostics.Debug.WriteLine($"Error reading from JSON file: {ex.Message}"); // Log any IO related errors.

                // Step 6: Return null if an error occurs, as the reading operation cannot be completed successfully.
                return null; // Return null if any error occurs while reading the file.
            }
        }

        /// <summary>
        /// Reads the content of the specified JSON file and deserializes it into a list of objects 
        /// of the specified type (entityType). If the JSON data is empty or consists only of whitespace, 
        /// the method returns null. Otherwise, it deserializes the data and casts it to the appropriate type.
        /// </summary>
        /// <param name="jsonFile">The path to the JSON file to read.</param>
        /// <param name="entityType">The type of the objects in the list that the JSON data will be deserialized into.</param>
        /// <returns>
        /// Returns an object representing the deserialized list of entities. If the JSON data is empty 
        /// or consists only of whitespace, the method returns null. Otherwise, it returns the deserialized list 
        /// of the specified entity type.
        /// </returns>
        public static object ReadAndDeserializeJsonData(string jsonFile, Type entityType)
        {
            // Step 1: Read the entire content of the specified JSON file into a string.
            // The File.ReadAllText method reads all the content from the file at once. 
            // This method is suitable for smaller files that can fit into memory.
            // For very large files, consider using a streaming approach instead.
            var jsonData = File.ReadAllText(jsonFile);  // Read all content in one line

            // Step 2: Check if the read content is null, empty, or consists only of whitespace.
            // The string.IsNullOrWhiteSpace() method checks if the string is either null, empty, or contains 
            // only whitespace characters (spaces, tabs, etc.). In such cases, there's no valid data to deserialize, 
            // so we return null. This prevents deserialization attempts on invalid data.
            return string.IsNullOrWhiteSpace(jsonData)
                // If the content is empty or contains only whitespace, return null, as there is no valid data.
                ? null
                // Otherwise, deserialize the JSON data into a list of the specified entity type.
                // JsonConvert.DeserializeObject is used to deserialize the JSON string into a list of objects. 
                // The type of the list is dynamically constructed using MakeGenericType, based on the 'entityType' parameter.
                : TypeCastingHelper.CastList(
                    JsonConvert.DeserializeObject(jsonData, typeof(List<>).MakeGenericType(entityType)),
                    entityType
                );
        }
        #endregion

        #region UpdateOrAddtoJson Method
        /// <summary>
        /// Asynchronously updates an existing item in a JSON file or adds a new item if it does not exist.
        /// This method first reads the current data from the specified JSON file, then checks if an item
        /// matching the provided predicate exists. If an existing item is found, it is replaced with the new data.
        /// If no matching item is found, the new data is added to the list. Finally, the updated list is written back
        /// to the JSON file.
        /// </summary>
        /// <typeparam name="T">The type of the data in the list. T must be a reference type (class).</typeparam>
        /// <param name="filePath">The path to the JSON file where the data is stored.</param>
        /// <param name="matchPredicate">A function that takes an item of type T and returns a boolean indicating if it matches the criteria for updating.</param>
        /// <param name="newData">The new data that will either replace the existing data or be added to the list.</param>
        /// <returns>A Task representing the asynchronous operation.</returns>
        /// <exception cref="ArgumentNullException">Thrown if filePath or matchPredicate is null.</exception>
        /// <exception cref="IOException">Thrown if there are issues reading or writing to the file.</exception>
        /// <remarks>
        /// This method ensures that the data in the JSON file is always up-to-date. If an item with the matching
        /// criteria exists, it is replaced; otherwise, the new data is appended. The method utilizes asynchronous
        /// file I/O to ensure that the main thread is not blocked during the file operations.
        /// </remarks>
        public static async Task UpdateOrAddtoJson<T>(
            string filePath,
            Func<T, bool> matchPredicate,
            T newData) where T : class
        {
            // Step 1: Validate the input parameters to ensure they are not null or empty.

            // Check if the 'filePath' is null, empty, or consists only of white-space characters.
            // The 'filePath' represents the location of the JSON file, and it is crucial to ensure that this value is valid 
            // because we need a valid file path to read from or write to the file. If 'filePath' is null or empty, 
            // the method cannot proceed with reading or writing to the JSON file, and thus it throws an exception.
            if (string.IsNullOrWhiteSpace(filePath))
            {
                // The 'ArgumentNullException' is thrown to indicate that the 'filePath' is either null, empty, or consists only of white-space characters.
                // The 'nameof(filePath)' is used here to automatically retrieve the name of the parameter being validated, 
                // so the exception message clearly identifies which parameter is invalid.
                // Additionally, the message passed as the second argument provides more detail, explaining why the exception was thrown.
                throw new ArgumentNullException(nameof(filePath), "File path cannot be null or empty.");
            }

            // Check if the 'matchPredicate' function is null. 
            // The 'matchPredicate' is a function that defines the condition used to match items in the list of data objects.
            // If this parameter is null, the method cannot proceed with searching for the existing data in the JSON file.
            // The function is critical for finding an item to update or for deciding whether a new item needs to be added.
            if (matchPredicate == null)
            {
                // Similar to the previous check, an 'ArgumentNullException' is thrown when 'matchPredicate' is null.
                // This exception provides a descriptive message explaining that the predicate is necessary to perform the search operation,
                // and without it, the method cannot determine which items to update.
                // The 'nameof(matchPredicate)' retrieves the parameter's name, ensuring that the error message clearly references the invalid parameter.
                // This helps in debugging by indicating which specific parameter was improperly passed to the method.
                throw new ArgumentNullException(nameof(matchPredicate), "Match predicate cannot be null.");
            }

            // Step 2: Read the existing data from the JSON file asynchronously.
            // This operation reads the contents of the JSON file and deserializes it into a List<T> of objects.
            // If the file is empty or doesn't exist, an empty list is returned instead.
            var dataList = await ReadFromJsonFileAsync<List<T>>(filePath) ?? new List<T>();

            // Step 3: Find the existing data based on the matchPredicate.
            // The FirstOrDefault method searches through the dataList and returns the first item that matches 
            // the condition defined in the predicate. If no item matches, it returns null.
            var existingData = dataList.FirstOrDefault(matchPredicate);

            if (existingData != null)
            {
                // Step 4: If the item exists, replace it with the new data.
                // We find the index of the existing data in the list and replace it with the newData.
                // This ensures that the updated item is stored in the same position in the list.
                var index = dataList.IndexOf(existingData);
                dataList[index] = newData; // Replace the existing data at the found index with the new data.
            }
            else
            {
                // Step 5: If the item does not exist, add the new data to the list.
                // The newData is appended to the end of the list.
                dataList.Add(newData);
            }

            // Step 6: Write the updated list back to the JSON file asynchronously.
            // After modifying the list, we serialize the updated data back to the JSON file.
            // This operation overwrites the existing file with the new list, ensuring that the file contains
            // the latest data.
            await WriteToJsonFileAsync(filePath, dataList);
        }
        #endregion

        #region WriteToJsonFileAsync Method
        /// <summary>
        /// Asynchronously writes the provided data (of type T) to a specified JSON file.
        /// The method first serializes the provided data into a JSON string and then writes
        /// it to the specified file asynchronously. The file is created (or overwritten) 
        /// with the serialized data, ensuring that the file access mode allows reading and 
        /// writing by other processes.
        /// </summary>
        /// <typeparam name="T">The type of the data to be written to the file. T can be any class or object.</typeparam>
        /// <param name="filePath">The path to the file where the serialized data should be written.</param>
        /// <param name="data">The data (of type T) that needs to be written to the file. This data will be serialized into JSON format.</param>
        /// <returns>A Task representing the asynchronous write operation.</returns>
        /// <exception cref="ArgumentNullException">Thrown if the filePath is null or empty.</exception>
        /// <exception cref="IOException">Thrown if there is an issue writing the data to the file.</exception>
        /// <remarks>
        /// This method utilizes asynchronous file I/O operations to ensure that the calling thread 
        /// does not block while the file is being written. This is especially important for improving 
        /// responsiveness in UI applications or scenarios where large data sets are being written.
        /// </remarks>
        public static async Task WriteToJsonFileAsync<T>(string filePath, T data)
        {
            // Step 1: Check if the data is null
            // Before proceeding with any file I/O operations, we check if the provided 'data' is null.
            // If the data is null, we return immediately, as there's no need to attempt to write null data 
            // to a file. This ensures that we avoid unnecessary file write attempts and potential errors.
            if (data == null) return; // If the data is null, exit the method without writing anything.

            try
            {
                // Step 2: Serialize the data to JSON
                // Now that we have confirmed that the data is not null, we proceed to serialize it into a 
                // JSON string. Serialization converts the data from its object form into a string format 
                // that can be written to a text file. The Formatting.Indented option is used here to ensure 
                // that the resulting JSON string is human-readable with proper indentation (pretty-printing).
                string jsonData = JsonConvert.SerializeObject(data, Formatting.Indented);

                // Step 3: Write the serialized JSON to the file
                // We use a FileStream to open (or create) the file for writing. The FileMode.Create flag 
                // ensures that the file is created if it doesn't already exist, or overwritten if it does.
                // The FileAccess.Write flag ensures that the file is opened in write-only mode.
                // FileShare.ReadWrite allows other processes to read from or write to the file while 
                // it's being written to, without locking the file exclusively.

                using (var stream = new FileStream(filePath, FileMode.Create, FileAccess.Write, FileShare.ReadWrite))
                using (var writer = new StreamWriter(stream, Encoding.UTF8))
                {
                    // Step 4: Asynchronously write the JSON string to the file
                    // The WriteAsync method is called on the StreamWriter to asynchronously write the 
                    // JSON data to the file. This method does not block the calling thread while the 
                    // data is being written, improving the responsiveness of the application, especially 
                    // in UI or web applications.
                    await writer.WriteAsync(jsonData); // Write the JSON data asynchronously.
                }
            }
            catch (IOException ex)
            {
                // Step 5: Handle any file I/O exceptions
                // In case an error occurs while accessing or writing to the file (such as 
                // permission issues, disk full, or file locked by another process), we catch 
                // the IOException. Here, we simply log the error message using Debug.WriteLine, 
                // which writes the message to the debug output.
                System.Diagnostics.Debug.WriteLine($"Error writing to JSON file: {ex.Message}");
                // Optionally, you could rethrow the exception or handle it further, 
                // such as showing an error message to the user in a UI application.
            }
        }

        /// <summary>
        /// Asynchronously adds a list of items of type T to a specified JSON file.
        /// This method checks if the provided list is not null before attempting to write it 
        /// to the JSON file at the given file path. If the list is valid, it calls a helper 
        /// method to write the data asynchronously to the file.
        /// </summary>
        /// <typeparam name="T">The type of the objects in the list. T must be a class (reference type).</typeparam>
        /// <param name="updatedList">A list of objects of type T that will be written to the JSON file.</param>
        /// <param name="tempJsonFile">The path to the JSON file where the list will be written.</param>
        /// <returns>A Task representing the asynchronous write operation.</returns>
        /// <exception cref="ArgumentNullException">Throws if the updatedList is null.</exception>
        /// <exception cref="IOException">Throws if there is an error accessing or writing to the file.</exception>
        public static async Task AddTemptoJsonFile<T>(List<T> updatedList, string tempJsonFile) where T : class
        {
            // Step 1: Validate the provided list
            // The first thing we do is check if the list is not null. If the list is null,
            // we cannot proceed with writing the data to the file. Returning early in this 
            // case prevents any errors related to trying to write null data.
            if (updatedList != null)
            {
                // Step 2: Asynchronously write the list to the JSON file
                // Since file I/O operations can take time, we use an asynchronous method to
                // avoid blocking the calling thread. This improves the application's responsiveness, 
                // especially in UI-based or web-based applications.
                // 
                // The WriteToJsonFileAsync method (which is assumed to be defined elsewhere) 
                // handles the task of converting the list to JSON format and writing it to 
                // the specified file asynchronously. The async-await pattern ensures that 
                // the calling thread does not block while the operation is in progress.
                await JsonHelper.WriteToJsonFileAsync(tempJsonFile, updatedList);
            }
            // Step 3: Handling null list (optional)
            // If the provided updatedList is null, we don't need to do anything. 
            // In this case, the method simply does nothing. Depending on the use case, 
            // it may be appropriate to throw an exception or log a warning here.
            // For now, we assume that a null list simply means no data to write.
        }

        #endregion

        #region DeserializeDataList Method
        /// <summary>
        /// This method is responsible for reading a JSON file located at the specified file path, 
        /// deserializing the content of the file into a list of objects of a specified type (T), 
        /// and returning that list. If the file path is invalid, the file doesn’t exist, 
        /// or if an error occurs during reading or deserialization, the method handles these situations 
        /// gracefully and returns an empty list. Any issues during the process, such as file access errors 
        /// or deserialization problems, will throw a detailed exception with useful context.
        /// </summary>
        /// <typeparam name="T">The type of the objects to be deserialized. T must be a reference type (i.e., a class).</typeparam>
        /// <param name="jsonFilePath">The full path to the JSON file that contains the data to be deserialized.</param>
        /// <returns>
        /// A List of objects of type T that were deserialized from the JSON file. If the file doesn’t exist or an error 
        /// occurs during reading or deserialization, an empty list will be returned. If any error occurs, an exception will 
        /// be thrown detailing the issue.
        /// </returns>
        /// <exception cref="InvalidOperationException">Throws an exception if there’s an error during file reading or deserialization.</exception>
        public static List<T> DeserializeDataList<T>(string jsonFilePath) where T : class
        {
            // Step 1: Validate the file path
            // We first check whether the file path provided is valid. The path must be a non-null, non-empty string 
            // and must point to an existing file. If either of these conditions is not met, there's no need to continue 
            // with the deserialization process, so we return an empty list immediately.
            if (string.IsNullOrWhiteSpace(jsonFilePath) || !File.Exists(jsonFilePath))
            {
                // If the file path is invalid or the file doesn't exist, we immediately return an empty list.
                // This is important because attempting to read from a non-existent or invalid file would cause 
                // an error, so we prevent that by returning an empty list here.
                return new List<T>();  // Returning an empty list indicates that no valid data was found.
            }

            try
            {
                // Step 2: Read the content of the JSON file
                // Now that we’ve validated the file path, we proceed to read the content of the JSON file.
                // The File.ReadAllText method is used to read the entire content of the file into a string.
                // If the file is too large or malformed, this could potentially cause performance issues or exceptions, 
                // so it's important to have appropriate error handling around this operation (which will be covered later).
                string jsonData = File.ReadAllText(jsonFilePath);

                // Step 3: Check for empty or whitespace content
                // After reading the file, we need to determine if the content is empty or consists solely of whitespace.
                // If the file contains no data, we cannot deserialize it, so we return an empty list in this case.
                // This is a defensive measure to prevent unnecessary deserialization attempts that would not yield meaningful data.
                return string.IsNullOrWhiteSpace(jsonData)
                    ? new List<T>()  // If the file is empty or contains only whitespace, return an empty list.
                    : JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>();
                // If the file contains valid JSON data, we attempt to deserialize it into a List<T>. 
                // If deserialization fails and returns null, we return an empty list to ensure safe behavior.
            }
            catch (Exception ex)
            {
                // Step 4: Exception handling
                // This section handles any exceptions that occur during the file reading or deserialization process.
                // There are many potential issues that could arise here: 
                // - The file might not be accessible due to file permission issues (IOException).
                // - The content of the file could be malformed or not match the expected JSON format (JsonException).
                // - Other general errors such as unexpected nulls or missing data (e.g., deserialization mismatches).
                // The exception handling provides detailed information about what went wrong and where, 
                // which is crucial for debugging any issues that arise during runtime.
                throw new InvalidOperationException($"Error reading JSON file: {jsonFilePath}", ex);
                // The original exception (ex) is passed as the inner exception to retain full details.
                // This allows the calling code to inspect the original error and context.
                // This step ensures that users of this method are informed of the underlying cause of the failure.
            }
        }
        #endregion

        #region UpdateJsonFileData Method
        /// <summary>
        /// This method updates data in a JSON file. It reads the existing list of objects from the JSON file,
        /// searches for an existing object matching the predicate, and applies the update action if a match is found.
        /// If no match is found, the new data is added to the list. The method ensures that the updated list is then written 
        /// back to the JSON file. If there are issues during reading, updating, or writing the file, exceptions are thrown.
        /// </summary>
        /// <typeparam name="T">The type of the objects in the list stored in the JSON file. This type must be a reference type (class) and have a parameterless constructor.</typeparam>
        /// <param name="jsonFilePath">The path to the JSON file containing the list of objects.</param>
        /// <param name="updatedData">The data to be added if no match is found for the predicate.</param>
        /// <param name="predicate">The condition used to search for an existing object in the list. It returns `true` for a match and `false` otherwise.</param>
        /// <param name="updateAction">The action that is applied to an object when it is found. It takes the object and returns the updated version of it.</param>
        /// <returns>
        /// Returns `true` if the update operation was successful (either by updating an existing item or adding a new one), 
        /// and `false` if the file path was invalid or the file didn't exist.
        /// </returns>
        public static bool UpdateJsonFileData<T>(string jsonFilePath, T updatedData, Func<T, bool> predicate, Func<T, T> updateAction) where T : class, new()
        {
            // Step 1: Validate the file path and ensure the file exists.
            // Before proceeding, we make sure the file path is valid and the file exists. 
            // If the file path is null, empty, or the file doesn't exist, we exit early and return false.
            if (string.IsNullOrWhiteSpace(jsonFilePath) || !File.Exists(jsonFilePath))
            {
                // Early exit: If the file doesn't exist or the file path is invalid, no further operations are performed.
                return false; // Return false to indicate that the update operation was not performed.
            }

            try
            {
                // Step 2: Read the existing JSON file and deserialize it into a list of objects.
                List<T> jsonList;

                // Using StreamReader to open and read the contents of the JSON file.
                using (var reader = new StreamReader(jsonFilePath))
                {
                    // Read the entire content of the file as a string.
                    string jsonData = reader.ReadToEnd();

                    // Check if the JSON file is empty or contains only whitespace.
                    // If the file is empty, initialize an empty list to hold the objects.
                    // If the file contains valid JSON, deserialize it into a list of objects of type T.
                    jsonList = string.IsNullOrWhiteSpace(jsonData)
                        ? new List<T>() // If the file is empty, initialize an empty list.
                        : JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>(); // Deserialize into a list, or initialize an empty list if deserialization fails.
                }

                // Step 3: Search for an existing item in the list that matches the predicate.
                // The predicate function is used to filter and find an item based on the condition defined by the user.
                var itemToUpdate = jsonList.FirstOrDefault(predicate);

                // Step 4: If an item is found, apply the update action; otherwise, add a new item.
                if (itemToUpdate != null)
                {
                    // The item was found in the list. Apply the update action to the item.
                    // The updateAction function is responsible for updating the properties of the item.
                    itemToUpdate = updateAction(itemToUpdate); // Update the item using the provided update action.
                }
                else
                {
                    // If no matching item is found, we add the updatedData as a new entry to the list.
                    jsonList.Add(updatedData); // Add the new data to the list.
                }

                // Step 5: Write the updated list back to the JSON file.
                // Now that we have updated the list (either by modifying an existing item or adding a new one), 
                // we need to serialize the list back to the JSON file to save the changes.
                using (var writer = new StreamWriter(jsonFilePath, false, Encoding.UTF8)) // Open the file for writing (overwrite mode).
                {
                    // Serialize the list of objects back to JSON format.
                    // `Formatting.Indented` ensures the JSON is neatly formatted with proper indentation for readability.
                    writer.Write(JsonConvert.SerializeObject(jsonList, Formatting.Indented)); // Write the serialized list back to the file.
                }

                // Step 6: Return true to indicate that the operation was successful.
                // The update or addition was successfully completed and the file was updated.
                return true;
            }
            // Step 7: Exception handling for JSON parsing errors.
            // If there is an issue reading the file or deserializing the JSON content (e.g., malformed JSON), an exception is thrown.
            // We catch the exception and rethrow it with a detailed error message for better debugging.
            catch (JsonException ex)
            {
                throw new InvalidOperationException($"Error reading the file: {jsonFilePath}", ex); // Provide detailed error information.
            }
            // Step 8: Exception handling for file access errors.
            // If there is an issue accessing the file (e.g., file locked, no permission to access), an exception is thrown.
            catch (IOException ex)
            {
                throw new InvalidOperationException($"Couldn't access the file: {jsonFilePath}", ex); // Provide detailed error information.
            }
        }
        #endregion

        #region RemoveJsonFileData Method
        /// <summary>
        /// This method removes specific items from a JSON file based on a filtering condition provided by a predicate function.
        /// The items to be removed are identified by applying the predicate to each item in the list read from the JSON file.
        /// After the matching items are found, they are removed from the list, and the updated list is written back to the same JSON file.
        /// 
        /// <para>
        /// The file content is deserialized into a list of objects of type T, which must implement the IHasId interface. The predicate 
        /// is applied to each item to identify those that should be removed. If any matching items are found, they are removed from the 
        /// list, and the file is updated accordingly. The method handles file validation, reading, JSON deserialization, item removal, 
        /// and saving the updated list back to the file. It also includes error handling for potential exceptions during the process, 
        /// such as issues with file access or invalid JSON format.
        /// </para>
        /// 
        /// <b>Flow of Execution:</b>
        /// 1. Validate the file path and ensure the file exists.
        /// 2. Read the content of the file into a string.
        /// 3. Deserialize the string into a list of objects of type T.
        /// 4. Filter the items in the list based on the provided predicate and remove the matching items.
        /// 5. Write the modified list back to the JSON file.
        /// 6. Handle errors for file reading, JSON parsing, and file writing.
        /// 
        /// <b>Exceptions:</b>
        /// The method will throw an `InvalidOperationException` if there are any issues during the process.
        /// A `JsonException` will be thrown if there's an issue reading or deserializing the JSON content, 
        /// and an `IOException` will be thrown for any issues related to file access.
        /// </summary>
        /// <typeparam name="T">The type of objects stored in the JSON file. This type must implement the `IHasId` interface.</typeparam>
        /// <param name="jsonFilePath">The path to the JSON file from which data will be removed.</param>
        /// <param name="predicate">A predicate function used to determine which items should be removed from the JSON file.</param>
        public static void RemoveJsonFileData<T>(string jsonFilePath, Func<T, bool> predicate) where T : class, IHasId
        {
            // Step 1: Validate that the file path is correct and the file exists.
            // If the file path is null, empty, or the file does not exist, the method will simply return without performing any operation.
            // This check prevents unnecessary errors or exceptions when the file is missing or incorrectly specified.
            if (string.IsNullOrWhiteSpace(jsonFilePath) || !File.Exists(jsonFilePath))
            {
                // Early exit: No further action is needed if the file path is invalid or the file doesn't exist.
                return; // Exit the method as there is no file to work with.
            }

            try
            {
                // Step 2: Read the contents of the JSON file into a string.
                // We use a StreamReader to read the entire contents of the file. This string will later be deserialized into a list of objects.
                List<T> jsonList;

                using (var reader = new StreamReader(jsonFilePath)) // Open the file using StreamReader
                {
                    // Read the entire content of the file as a string.
                    string jsonData = reader.ReadToEnd();

                    // Step 3: Check if the file is empty or contains only whitespace.
                    // If the file is empty or contains only whitespace, exit the method immediately since there's nothing to remove.
                    if (string.IsNullOrWhiteSpace(jsonData))
                    {
                        // Early exit: If the file is empty or just contains whitespace, no further processing is required.
                        return; // Exit the method as there is no data to process.
                    }

                    // Step 4: Deserialize the JSON string into a list of objects of type T.
                    // If the deserialization is successful, we proceed. If not, the default value (empty list) is used.
                    // The JsonConvert.DeserializeObject method is used here to convert the raw JSON string into a list of objects.
                    // If the file is properly formatted, it will deserialize into a list of objects. If there are issues, we will handle them later.
                    jsonList = JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>(); // Ensure we never work with a null list.
                }

                // Step 5: Find the items that match the condition specified by the predicate.
                // The predicate function is provided as an argument to the method and is used to filter out the items that should be removed.
                // We use LINQ's `Where` method to apply the predicate to all the items in the jsonList and return the matching items.
                var itemsToRemove = jsonList.Where(predicate).ToList();

                // Step 6: If any items were found that match the predicate, proceed to remove them from the list.
                if (itemsToRemove.Any()) // Check if there are any items that meet the removal criteria.
                {
                    // Remove all the items in the jsonList that match the itemsToRemove collection.
                    // This is done using the `RemoveAll` method, which removes all occurrences of the items from the list.
                    jsonList.RemoveAll(x => itemsToRemove.Contains(x)); // Remove the identified items from the list.

                    // Step 7: After removing the items, we need to write the updated list back to the JSON file.
                    // This step overwrites the old content with the new content, which does not include the removed items.
                    // We use a StreamWriter to open the file and write the updated data.
                    using (var writer = new StreamWriter(jsonFilePath, false, Encoding.UTF8)) // False to overwrite the file.
                    {
                        // Serialize the updated list back into JSON format and write it to the file.
                        // We use `Formatting.Indented` to ensure that the resulting JSON is human-readable and neatly formatted.
                        writer.Write(JsonConvert.SerializeObject(jsonList, Formatting.Indented)); // Write the updated list as indented JSON.
                    }
                }
            }
            // Step 8: Error Handling - JSON parsing errors.
            // If there is an issue reading or deserializing the JSON file, an exception will be thrown.
            // We catch the exception and rethrow it as an InvalidOperationException, including the original exception for debugging.
            catch (JsonException ex)
            {
                // This will be thrown if there are any issues with JSON deserialization (e.g., malformed JSON).
                throw new InvalidOperationException($"Error reading or parsing JSON file: {jsonFilePath}", ex); // Detailed error message.
            }
            // Step 9: Error Handling - File access errors.
            // If there is an issue with accessing the file (e.g., permission issues, file being locked, etc.), this exception is caught.
            catch (IOException ex)
            {
                // This will be thrown if there are issues with reading or writing to the file (e.g., file permissions, file locks).
                throw new InvalidOperationException($"File access error: {jsonFilePath}", ex); // Provide a detailed error message.
            }
        }

        /// <summary>
        /// This method is designed to handle the deletion process of specific items in a given table based on a temporary JSON deletion file. 
        /// The method reads a deletion file stored in the provided temporary folder path, deserializes the contents into a list of items
        /// implementing the IHasId interface, and returns those items. If the file does not exist or contains no data, it returns an empty list.
        /// This is useful for scenarios where deletion operations are tracked and managed separately in temporary files, before being applied
        /// to a database or other data store.
        ///
        /// The method is generic and uses reflection to ensure that the entity type passed to it is correctly handled during the deserialization 
        /// process. This ensures the deletion operation is versatile, and works for any entity type that implements the IHasId interface, 
        /// which is expected to have an Id property used to identify the item.
        /// 
        /// Steps for processing:
        /// 1. Constructs the file path for the deletion file using the table name and provided temp folder path.
        /// 2. Verifies whether the deletion file exists in the specified location.
        /// 3. Reads the contents of the file into a string.
        /// 4. If the file has valid data, the method deserializes the data into a List of the specified entity type.
        /// 5. If the file is either missing or empty, an empty list is returned.
        /// 6. If the deserialization is successful, the list is returned as a `List<IHasId>` containing all items marked for deletion.
        /// 7. In case of any errors during deserialization, an exception is thrown to alert the developer to potential issues with the 
        ///    format of the deletion data or its compatibility with the entity type.
        ///
        /// This method is primarily used when deletion information is tracked in a file, such as in a temporary staging area, and needs to be 
        /// processed separately from the main database. It's a key component for deletion tracking and applying such deletions based on the 
        /// contents of a JSON file.
        /// </summary>
        /// <param name="tempFolderPath">The folder path where the deletion JSON file is stored. This is typically a temporary folder used to store staged deletion operations before applying them to a database.</param>
        /// <param name="tableName">The name of the table for which deletions are being processed. This helps identify the deletion file specific to that table.</param>
        /// <param name="entityType">The type of the entity (table) that the deletion operation applies to. This type must implement the IHasId interface, which provides the `Id` property used for identifying items to delete.</param>
        /// <returns>A list of items marked for deletion, each of which implements the IHasId interface. These items can then be processed or removed from the database accordingly.</returns>
        public static List<IHasId> ProcessDeleteFile(string tempFolderPath, string tableName, Type entityType)
        {
            // Step 1: Construct the file path to the deletion file by combining the provided temporary folder path and the table name.
            // The deletion file is expected to be named in the format "DeleteItem#<tableName>#.json".
            var deleteFilePath = Path.Combine(tempFolderPath, $"DeleteItem#{tableName}#.json");

            // Step 2: Check if the deletion file exists at the constructed file path.
            // If the file does not exist, there's nothing to delete, so we return an empty list.
            if (!File.Exists(deleteFilePath)) return new List<IHasId>();

            // Step 3: Read the entire contents of the deletion file into a string variable.
            var deleteJsonData = File.ReadAllText(deleteFilePath);

            // Step 4: Handle cases where the file is empty or contains only whitespace.
            // If the file is empty, there's nothing to deserialize, so we return an empty list.
            // Otherwise, we proceed to deserialize the data into a list of the appropriate entity type.
            return string.IsNullOrWhiteSpace(deleteJsonData)
                // If the deletion file is empty or contains only whitespace, return an empty list.
                ? new List<IHasId>()
                // Step 5: Deserialize the JSON data into a List of the specified entity type.
                // We use reflection to make the correct type of list based on the provided `entityType`.
                // `typeof(List<>).MakeGenericType(entityType)` ensures the deserialization matches the type provided.
                : JsonConvert.DeserializeObject(deleteJsonData, typeof(List<>).MakeGenericType(entityType)) is IEnumerable deleteItems
                    // If deserialization is successful, cast the items into a List<IHasId> and return them.
                    // We cast the items to the IHasId interface to ensure the items can be identified by their Id property.
                    ? deleteItems.Cast<IHasId>().ToList()
                    // Step 6: If deserialization fails, throw an InvalidOperationException indicating a problem with the data format.
                    // This could happen if the file content doesn't match the expected structure or entity type.
                    : throw new InvalidOperationException($"Failed to deserialize delete list for type: {entityType.FullName}");
        }

        /// <summary>
        /// This method is responsible for updating a specific table in the database, using the provided data
        /// and dynamically calling the appropriate update method for the given entity type.
        /// 
        /// The method first retrieves the DbSet for the specified table name, then dynamically casts the DbSet
        /// to the appropriate generic type. It invokes the corresponding database update logic in the DbHelper class,
        /// passing the environment list (envList) and delete list (deleteListConverted) as parameters to update the table.
        /// 
        /// This method relies on reflection to find and call methods dynamically, making it flexible and capable of working
        /// with any table and entity type without requiring manual method calls for each table or entity.
        /// 
        /// Key steps in the method:
        /// 1. Opens a new database context to interact with the database.
        /// 2. Retrieves the DbSet property for the specified table dynamically from the DbContext.
        /// 3. Dynamically casts the DbSet to the appropriate type for the specified entity type.
        /// 4. Retrieves the correct update method from the DbHelper class based on the entity type.
        /// 5. Invokes the update method, passing the lists of environment data and deleted items as parameters.
        /// </summary>
        /// <param name="tableName">The name of the table to update in the database.</param>
        /// <param name="entityType">The type of the entity associated with the table.</param>
        /// <param name="envList">The list of environment data to be processed for the update.</param>
        /// <param name="deleteListConverted">The list of deleted items that need to be processed for the update.</param>
        public static void PerformDatabaseUpdate(string tableName, Type entityType, object envList, object deleteListConverted, string idPropertyName = "Id")
        {
            // Step 1: Open a new database context to interact with the database.
            // The 'using' block ensures that the dbContext is disposed of automatically when done,
            // preventing memory leaks and ensuring database connections are properly closed.
            using (var dbContext = new AppDbContext())
            {
                // Step 2: Retrieve the DbSet for the specified table name dynamically from the DbContext.
                // Using reflection, we obtain the property corresponding to the DbSet for the specified tableName.
                // If the DbSet property is not found or is null, an exception is thrown to indicate that the table was not found.
                var dbSetProperty = dbContext.GetType().GetProperty(tableName);
                var tableDbSet = dbSetProperty?.GetValue(dbContext)
                                  ?? throw new InvalidOperationException($"Table '{tableName}' not found or DbSet is null.");

                // Step 3: Dynamically cast the DbSet to the appropriate type for the specified entity type.
                // We use a helper method (TypeCastingHelper.CastDbSet) to cast the DbSet into the correct type
                // corresponding to the entityType parameter. This step allows the method to be flexible for
                // any table or entity type, instead of hardcoding each specific table and entity.
                var tableDbSetGeneric = TypeCastingHelper.CastDbSet(entityType, tableDbSet);

                // Step 4: Retrieve the correct update method from the DbHelper class based on the entity type.
                // Using reflection, we dynamically obtain the update method from the DbHelper class.
                // The 'MakeGenericMethod' is called to create a generic method for the entityType, so that
                // the correct method for the specified entity can be invoked.
                var updateMethod = typeof(DbHelper)  // Use typeof(DbHelper) instead of this.GetType()
                    .GetMethod(nameof(DbHelper.DbSet))  // Getting the method name DbSet from DbHelper class
                    .MakeGenericMethod(entityType);    // Make it a generic method for the given entity type

                // Step 5: Invoke the update method, passing the environment data and deleted items as parameters.
                // The 'Invoke' method is used to dynamically call the update method on the DbHelper class.
                // The parameters are passed in as an array: the environment list (envList), the delete list (deleteListConverted),
                // and the generic DbSet for the appropriate entity type.
                updateMethod.Invoke(null, new[] { envList, deleteListConverted, tableDbSetGeneric, idPropertyName });
            }
        }
        /// <summary>
        /// This asynchronous method is responsible for removing an item from a JSON file based on a specified selected item.
        /// It searches for the item in the existing JSON data, removes it, and handles the item deletion by saving it into a 
        /// separate delete file before updating the main JSON file.
        /// 
        /// The method works generically for any type T that implements the IHasId interface, which ensures that each item has
        /// a unique identifier that can be used to locate and remove the item from the JSON list. The method handles different 
        /// property names (IdTemp or Id) for identifying the item in the list, offering flexibility in its application.
        /// 
        /// Key steps in the method:
        /// 1. Reads the JSON data from the specified file asynchronously.
        /// 2. Deserializes the JSON data into a list of objects of type T.
        /// 3. Searches for the selected item in the list by comparing the item's ID (either IdTemp or Id).
        /// 4. Removes the identified item from the list if it exists.
        /// 5. If the item is successfully removed, checks if it should be saved into a separate "deleted items" file.
        /// 6. Writes the updated list of items back to the original JSON file and handles the deletion of the removed item.
        /// </summary>
        /// <param name="selectedItem">The item to remove from the JSON file. The item must implement IHasId.</param>
        /// <param name="tempFolderPath">The path to the folder where the deleted items are stored.</param>
        /// <param name="tempJsonFile">The path to the JSON file from which the item will be removed.</param>
        /// <typeparam name="T">The type of the item to remove, which must implement the IHasId interface.</typeparam>
        /// <returns>A Task that represents the asynchronous operation.</returns>
        public static async Task RemoveDataFromJsonAsync<T>(T selectedItem, string tempFolderPath, string tempJsonFile) where T : class, IHasId
        {
            // Step 1: Read the JSON data from the file asynchronously.
            // The method first reads all the contents of the JSON file specified by 'tempJsonFile'.
            // It uses 'File.ReadAllTextAsync' to ensure the operation is non-blocking, as file reading 
            // can take time, especially if the file is large.
            var jsonData = await File.ReadAllTextAsync(tempJsonFile);

            // Step 2: Check if the JSON data is valid.
            // If the file is empty or the content consists only of whitespace, the method returns early
            // to avoid performing unnecessary operations.
            if (string.IsNullOrWhiteSpace(jsonData)) return;

            // Step 3: Deserialize the JSON data into a list of items of type T.
            // The method uses 'JsonConvert.DeserializeObject' from the Newtonsoft.Json library to 
            // convert the JSON string into a list of objects. If the deserialization fails or the 
            // file is empty, it initializes an empty list of T.
            var itemList = JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>();

            // Step 4: Identify the property to check for item equality (IdTemp or Id).
            // The method checks if the type T has a property named "IdTemp". If so, it uses this property
            // for comparison when searching for the item to remove. If "IdTemp" is not present, it defaults
            // to using the "Id" property, which is part of the IHasId interface and represents the unique identifier.
            var idTempProperty = typeof(T).GetProperty("IdTemp");

            // Step 5: Search for the item in the list using either the "IdTemp" or "Id" property.
            // If the IdTemp property exists, the method compares the value of IdTemp from the selected item
            // to the IdTemp value in each item in the list. If IdTemp is null, it falls back to comparing 
            // the "Id" property using the IHasId interface.
            var itemToRemove = idTempProperty != null
                ? itemList.FirstOrDefault(item => idTempProperty.GetValue(item)?.Equals(idTempProperty.GetValue(selectedItem)) == true)
                : itemList.FirstOrDefault(item => item.Id == selectedItem.Id);

            // Step 6: Check if the item was found in the list.
            // If the item is not found, the method simply returns early, as there is nothing to remove.
            if (itemToRemove == null) return;

            // Step 7: Remove the item from the list.
            // If the item was found, it is removed from the list using the List.Remove method.
            itemList.Remove(itemToRemove);

            // Step 8: Handle the deletion of the item.
            // If the item's Id is not zero, the method proceeds to save it into a separate "deleted items" file.
            // This is useful for tracking which items have been deleted without completely losing them.
            if (itemToRemove.Id != 0)
            {
                // Construct the path to the delete file based on the table name, using DbHelper.
                string deleteFilePath = Path.Combine(tempFolderPath, $"Deleteitem#{DbHelper.GetTableNameFromDbSet<T>()}#.json");

                // Step 9: Read the existing deleted items from the delete file.
                // If the file exists, the method reads the contents and deserializes them into a list.
                // If the file doesn't exist, it initializes an empty list of deleted items.
                var existingDeletedItems = File.Exists(deleteFilePath)
                    ? JsonConvert.DeserializeObject<List<T>>(await File.ReadAllTextAsync(deleteFilePath)) ?? new List<T>()
                    : new List<T>();

                // Step 10: Add the removed item to the list of deleted items.
                // The removed item is added to the list of deleted items, and the updated list is then saved.
                existingDeletedItems.Add(itemToRemove);

                // Step 11: Save the updated list of deleted items back to the delete file.
                // The updated list is serialized to a JSON string and written to the delete file asynchronously.
                await File.WriteAllTextAsync(deleteFilePath, JsonConvert.SerializeObject(existingDeletedItems, Formatting.Indented));
            }

            // Step 12: Write the updated item list back to the original JSON file.
            // After removing the item from the main list and handling the deleted items, the method updates
            // the main JSON file by calling 'AddTemptoJsonFile' and passing the modified list.
            await AddTemptoJsonFile(itemList, tempJsonFile);
        }
        #endregion
        #region IsValidJson Method
        /// <summary>
        /// This method checks if a given string is a valid JSON format. It attempts to parse the string 
        /// using the Newtonsoft.Json library, specifically by using the 'JToken.Parse' method. 
        /// If the string can be parsed successfully, it is considered a valid JSON string, and the method 
        /// returns true. If the string cannot be parsed (i.e., it's not valid JSON), it will return false.
        /// </summary>
        /// <param name="json">The string that needs to be checked for valid JSON format.</param>
        /// <returns>Returns 'true' if the input string is valid JSON, otherwise returns 'false'.</returns>
        public static bool IsValidJson(string json)
        {
            try
            {
                // Attempt to parse the provided 'json' string using the 'JToken.Parse' method
                //
                // The 'JToken.Parse' method is part of the Newtonsoft.Json library (also known as JSON.NET).
                // It is capable of parsing JSON data and converting it into a hierarchical structure of 
                // JSON tokens, which could represent various types of data such as objects, arrays, strings,
                // numbers, etc. If the string provided is a valid JSON string, it will be successfully 
                // parsed and this block of code will complete without errors.
                //
                // If the string is valid JSON, the 'Parse' method will parse it and we can safely assume that
                // the string conforms to the JSON standard. The method will return 'true' as the outcome.
                JToken.Parse(json);

                // If no exception was thrown by 'JToken.Parse', we can safely return 'true' 
                // as the JSON string is valid.
                return true;
            }
            catch
            {
                // If the 'JToken.Parse' method throws an exception, it means the input string 
                // is not valid JSON. This could occur for various reasons, such as:
                // - Syntax errors (e.g., missing commas, unbalanced braces)
                // - Invalid characters in the string
                // - Incorrect structure (e.g., an array where an object is expected)
                //
                // In this case, we catch the exception and return 'false' to indicate that the 
                // provided string is not valid JSON.
                return false;
            }
        }
        #endregion
        /// <summary>
        /// Retrieves a list of entities that need to be deleted from the specified table. 
        /// It processes the delete file located in a temporary folder, reads the relevant 
        /// data, and casts it into the appropriate entity type before returning the list.
        ///
        /// The method performs the following steps:
        /// 1. It invokes the <c>ProcessDeleteFile</c> method from <c>JsonHelper</c> to read and process 
        ///    the delete file associated with the specified <c>tableName</c> located in the provided 
        ///    <c>tempFolderPath</c>.
        /// 2. It uses the <c>TypeCastingHelper.CastList</c> method to cast the processed data into a list 
        ///    of the specified <c>entityType</c>.
        /// 3. It returns the list of entities (casted to the correct type) that are marked for deletion.
        ///
        /// Parameters:
        /// - <c>tableName</c>: The name of the table from which entities should be deleted.
        /// - <c>entityType</c>: The type of the entity that the list should be cast to.
        /// - <c>tempFolderPath</c>: The path to the temporary folder containing the delete file.
        ///
        /// Returns:
        /// - A list of entities of the specified <c>entityType</> that need to be deleted, 
        ///   as determined by the delete file.
        /// </summary>
        public static IList GetDeleteList(string tableName, Type entityType, string tempFolderPath)
        {
            // Step 1: Process the delete file to retrieve the data that specifies
            // the entities that need to be deleted. The process involves reading
            // the file associated with the given table name from the specified
            // temporary folder path.
            //
            // The 'JsonHelper.ProcessDeleteFile' method is responsible for reading
            // and processing the delete file. It will return a raw list of data 
            // that may not be in the correct entity type yet.
            //
            // The parameters passed to 'ProcessDeleteFile' are:
            // - 'tempFolderPath': The directory where the delete file is located.
            // - 'tableName': The name of the table that corresponds to the entities
            //                being deleted.
            // - 'entityType': The type of entities to be deleted (this will help
            //                 when casting the processed data into the correct type).
            var deleteFileData = JsonHelper.ProcessDeleteFile(tempFolderPath, tableName, entityType);

            // Step 2: The 'deleteFileData' returned from 'ProcessDeleteFile' is not
            // yet in the desired entity format, so we need to cast it to the specified
            // 'entityType'. To do this, we use the 'TypeCastingHelper.CastList' method,
            // which handles the casting of the raw data into the correct type.
            //
            // The 'TypeCastingHelper.CastList' method takes two parameters:
            // - 'deleteFileData': The data that was processed from the delete file.
            // - 'entityType': The target entity type to which the data should be casted.
            //
            // This results in a list of entities of the correct type (e.g., List<YourEntityType>).
            return TypeCastingHelper.CastList(deleteFileData, entityType);
        }
    }
    #region DbHelper Class
    // This static class contains helper methods for interacting with the Entity Framework DbContext and DbSets.
    // It provides functionalities for operations such as retrieving the table name associated with a DbSet,
    // and performing add, update, or delete operations on entities in the database.
    /// <summary>
    /// This class contains helper methods to interact with Entity Framework's DbContext and DbSet for CRUD operations.
    /// It includes functionalities such as retrieving the table name from the DbSet of a given entity type,
    /// and performing add, update, and delete operations on records in the database.
    /// </summary>
    public static class DbHelper
    {
        public static void NormalizeModelProperties<T>(IEnumerable<T> models)
        {
            foreach (var model in models)
            {
                var props = model.GetType()
                                 .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                 .Where(p => p.CanRead && p.CanWrite);

                foreach (var prop in props)
                {
                    var propType = prop.PropertyType;

                    if (propType == typeof(string))
                    {
                        var value = prop.GetValue(model) as string;
                        if (value == null)
                            prop.SetValue(model, "");
                    }
                    else if (propType == typeof(double) || propType == typeof(float))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(double?) || propType == typeof(float?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(int) || propType == typeof(int?) ||
                             propType == typeof(long) || propType == typeof(long?) ||
                             propType == typeof(uint) || propType == typeof(uint?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0);
                    }
                }
            }
        }
        /// <summary>
        /// Asynchronously loads data from the database based on the provided filter condition.
        /// This method ensures the directory for the temporary JSON file exists, checks whether the file is already present,
        /// and if not, retrieves data from the database by applying the filter condition and fetches the data asynchronously.
        /// </summary>
        /// <typeparam name="T">The entity type to load from the database. This type must be a class and have a parameterless constructor.</typeparam>
        /// <param name="whereCondition">The expression that represents the condition to filter data from the database.</param>
        /// <param name="tempJsonFile">The path to the temporary JSON file where data may be stored.</param>
        /// <param name="TitleText">The title text used as a default filter if no specific condition is provided.</param>
        /// <returns>A task representing the asynchronous operation that returns a list of entities matching the filter condition.</returns>
        public static async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition, string tempJsonFile, string titleText, string spec) where T : class, new()
        {
            try
            {
                // Validate parameters early to avoid invalid inputs leading to issues
                if (string.IsNullOrWhiteSpace(tempJsonFile))
                    throw new ArgumentException("tempJsonFile path must not be empty.");

                if (string.IsNullOrWhiteSpace(titleText))
                    throw new ArgumentException("TitleText must not be empty.");

                if (string.IsNullOrWhiteSpace(spec))
                    throw new ArgumentException("Spec must not be empty.");

                // Ensure the directory for storing the JSON file exists.
                // If the directory path doesn't exist, this method will create it.
                // This is critical to ensure the application doesn't fail when trying to write the file to a nonexistent path.
                EnsureDirectoryExists(tempJsonFile);

                // Check if the JSON file already exists at the specified path.
                // If the file is present, return an empty list because we assume the file contains valid data.
                // This step avoids redundant database queries and can be useful for caching or storing fetched data.
                if (IsJsonFilePresent(tempJsonFile))
                    return new List<T>();  // Return an empty list if the file is already present, avoiding unnecessary database queries.

                // Use a new instance of the AppDbContext to interact with the database.
                // The `using` statement ensures that the dbContext is disposed of properly after usage, 
                // which is critical for releasing database connections and resources.
                using var dbContext = new AppDbContext();

                // Ensure that the database is created if it doesn't already exist.
                // This is important for ensuring that the application is connected to a valid database.
                EnsureDatabaseCreated(dbContext);

                // Generate the query expression, which can be used to filter data based on the given condition or a default one.
                var query = GetQuery(whereCondition, titleText, spec);

                // Fetch the data from the database asynchronously, passing the generated query expression.
                // The await keyword ensures that the method doesn't block the thread while fetching data.
                // The result is returned as a list of entities that match the query.
                var result = await FetchDataAsync(dbContext, query);

                return result ?? new List<T>();
            }
            catch (UnauthorizedAccessException uaEx)
            {
                // Unauthorized file or directory access
                LogError("Access denied to file or directory: " + uaEx.Message);
                return new List<T>();
            }
            catch (DbUpdateException dbEx)
            {
                // Database update errors (e.g., schema mismatch)
                LogError("Database access error: " + dbEx.Message);
                return new List<T>();
            }
            catch (IOException ioEx)
            {
                // General IO issues
                LogError("File I/O error: " + ioEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                // Catch-all to prevent crashing due to unexpected errors
                LogError("Unexpected error in LoadDataFromDatabaseAsync: " + ex.Message);
                return new List<T>();
            }
        }

        private static void LogError(string message)
        {
            // Implement logging here: log to file, event viewer, or monitoring system
            Console.WriteLine($"[ERROR] {DateTime.Now}: {message}");
        }
        private static void LogError(string message, Exception ex)
        {
            // Replace with your logging framework or file output
            Console.WriteLine($"[ERROR] {DateTime.Now:yyyy-MM-dd HH:mm:ss} {message}");
            Console.WriteLine(ex.ToString());
        }
        public static async Task<List<T>> LoadDataFromDatabaseAllTimeAsync<T>(Expression<Func<T, bool>> whereCondition, string tempJsonFile, string titleText, string spec) where T : class, new()
        {
            try
            {
                // Validate input parameters
                if (string.IsNullOrWhiteSpace(tempJsonFile))
                    throw new ArgumentException("tempJsonFile path must not be empty.");

                if (string.IsNullOrWhiteSpace(titleText))
                    throw new ArgumentException("TitleText must not be empty.");

                if (string.IsNullOrWhiteSpace(spec))
                    throw new ArgumentException("Spec must not be empty.");

                EnsureDirectoryExists(tempJsonFile);

                using var dbContext = new AppDbContext();

                EnsureDatabaseCreated(dbContext);

                var query = GetQuery(whereCondition, titleText, spec);

                var result = await FetchDataAsync(dbContext, query);

                return result ?? new List<T>();
            }
            catch (UnauthorizedAccessException uaEx)
            {
                LogError("Access denied to file or directory: " + uaEx.Message);
                return new List<T>();
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database access error: " + dbEx.Message);
                return new List<T>();
            }
            catch (IOException ioEx)
            {
                LogError("File I/O error: " + ioEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
                return new List<T>();
            }
        }


        public static async Task<List<T>> LoadDataFromDatabaseAllTimeAsync<T>(Expression<Func<T, bool>> whereCondition, string titleText, string spec) where T : class, new()
        {
            try
            {

                if (string.IsNullOrWhiteSpace(titleText))
                throw new ArgumentException("TitleText must not be empty.");

                if (string.IsNullOrWhiteSpace(spec))
                    throw new ArgumentException("Spec must not be empty.");


                using var dbContext = new AppDbContext();

                EnsureDatabaseCreated(dbContext);

                var query = GetQuery(whereCondition, titleText, spec);

                var result = await FetchDataAsync(dbContext, query);

                return result ?? new List<T>();
            }
            catch (UnauthorizedAccessException uaEx)
            {
                LogError("Access denied to file or directory: " + uaEx.Message);
                return new List<T>();
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database access error: " + dbEx.Message);
                return new List<T>();
            }
            catch (IOException ioEx)
            {
                LogError("File I/O error: " + ioEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
                return new List<T>();
            }
        }

        public static async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition) where T : class, new()
        {
            try
            {
                if (whereCondition == null)
                    throw new ArgumentNullException(nameof(whereCondition), "Query condition cannot be null.");

                // Use a new instance of the AppDbContext to interact with the database.
                // The `using` statement ensures that the dbContext is disposed of properly after usage, 
                // which is critical for releasing database connections and resources.
                using var dbContext = new AppDbContext();

                // Ensure that the database is created if it doesn't already exist.
                // This is important for ensuring that the application is connected to a valid database.
                EnsureDatabaseCreated(dbContext);

                // Fetch the data from the database asynchronously, passing the generated query expression.
                // The await keyword ensures that the method doesn't block the thread while fetching data.
                // The result is returned as a list of entities that match the query.
                var result = await FetchDataAsync(dbContext, whereCondition);

                return result ?? new List<T>();
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database update error: " + dbEx.Message);
                return new List<T>();
            }
            catch (InvalidOperationException invEx)
            {
                LogError("Invalid database operation: " + invEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAsync: " + ex.Message);
                return new List<T>();
            }
        }
        /// <summary>
        /// Generates an expression that represents the query condition to filter data from the database.
        /// This method returns a filter condition, either based on the provided `whereCondition`
        /// or, if it's null, a default condition that matches the `Spec` property with the provided `TitleText`.
        /// </summary>
        /// <typeparam name="T">The entity type to generate the query for. This must be a class.</typeparam>
        /// <param name="whereCondition">The expression to filter data, which can be null if no condition is provided.</param>
        /// <param name="TitleText">The default title text used for filtering if no condition is provided.</param>
        /// <returns>An expression representing the query condition to filter data from the database.</returns>
        private static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition, string TitleText, string spec) where T : class
        {
            // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
            // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
            // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
            return whereCondition ?? (item => EF.Property<string>(item, spec) == TitleText);
        }
        /// <summary>
        /// Checks whether the specified temporary JSON file already exists.
        /// This method is useful for determining whether the data is already cached in the JSON file.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        /// <returns>True if the file exists; otherwise, false.</returns>
        private static bool IsJsonFilePresent(string tempJsonFile)
        {
            // The File.Exists method checks if the file exists at the provided path.
            // It returns true if the file is present, indicating that the application can use the file instead of querying the database.
            return File.Exists(tempJsonFile);
        }
        /// <summary>
        /// Ensures that the directory for the temporary JSON file exists.
        /// If the directory does not exist, it creates the directory structure.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        private static void EnsureDirectoryExists(string tempJsonFile)
        {
            // Get the directory part of the given file path by using Path.GetDirectoryName().
            // This method extracts the folder part of the file path, without the actual file name.
            // If the directory doesn’t exist, the next line will create it.
            if (!Directory.Exists(Path.GetDirectoryName(tempJsonFile)))
                // Directory.CreateDirectory() creates the directory structure at the given path.
                // If the directory already exists, this method does nothing, making it safe to call even if the directory is already present.
                Directory.CreateDirectory(Path.GetDirectoryName(tempJsonFile));
        }
        /// <summary>
        /// Ensures that the database is created if it doesn't already exist.
        /// This method is typically used during application startup to guarantee that the necessary database schema is present.
        /// </summary>
        /// <param name="dbContext">The database context to use for interacting with the database.</param>
        public static void EnsureDatabaseCreated(AppDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        /// <summary>
        /// Asynchronously fetches data from the database based on the provided query expression.
        /// This method uses the `query` expression to filter data from the DbSet of the entity type.
        /// </summary>
        /// <typeparam name="T">The entity type to fetch from the database.</typeparam>
        /// <param name="dbContext">The database context used to interact with the database.</param>
        /// <param name="query">The query expression to filter the data.</param>
        /// <returns>A task representing the asynchronous operation that returns the list of matching entities.</returns>
        public static async Task<List<T>> FetchDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        /// <summary>
        /// Retrieves the table name associated with a DbSet for a specific entity type.
        /// This method uses reflection to find the corresponding DbSet in the DbContext,
        /// and checks for a Table attribute on the entity type to determine the table name.
        /// If the Table attribute is not present, the name of the DbSet property itself is returned.
        /// </summary>
        /// <typeparam name="T">The entity type for which the table name is to be retrieved.</typeparam>
        /// <returns>The name of the table associated with the given entity type.</returns>
        /// <exception cref="InvalidOperationException">Thrown when the DbSet for the entity type is not found in the DbContext.</exception>
        public static string GetTableNameFromDbSet<T>() where T : class
        {
            // The "using" statement ensures that the DbContext is properly disposed after use, 
            // which is critical for resource management in EF.
            // The AppDbContext is the database context that represents the connection to the database.
            // This is instantiated in a "using" block so that it gets disposed of after the method execution ends.
            using (var dbContext = new AppDbContext())
            {
                // Here, we use reflection to inspect the properties of the DbContext class.
                // The BindingFlags.Public flag ensures that only public properties are considered,
                // while BindingFlags.Instance ensures that we look at instance-level properties.
                // The GetProperties method returns all the public instance properties of the DbContext.
                // We then use LINQ's FirstOrDefault method to find the first property of type DbSet<T>.
                var dbSetProperty = dbContext.GetType()
                                             .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                             .FirstOrDefault(p => p.PropertyType == typeof(DbSet<T>));

                // If the DbSet property is not found in the DbContext, we throw an InvalidOperationException.
                // This ensures that if the DbSet for the provided entity type T is missing in the DbContext,
                // the method provides clear feedback to the developer that the DbSet is not present.
                if (dbSetProperty == null)
                {
                    // The exception message includes the name of the type of T (i.e., the entity type)
                    // to provide more context about the error, helping the developer troubleshoot the issue.
                    throw new InvalidOperationException($"DbSet for type '{typeof(T).Name}' not found in the context.");
                }

                // If the Table attribute is present on the entity type, we use reflection to retrieve it.
                // The Table attribute in Entity Framework specifies the name of the database table 
                // that the entity type is mapped to. If the Table attribute is found, we return its Name property.
                // If the Table attribute is not present, the code proceeds to return the name of the DbSet property.
                var tableAttribute = typeof(T).GetCustomAttributes(typeof(TableAttribute), false)
                                              .FirstOrDefault() as TableAttribute;

                // If the Table attribute is present, its Name property is returned.
                // If the Table attribute is not found, we return the name of the DbSet property as a fallback.
                return tableAttribute?.Name ?? dbSetProperty.Name;
            }
        }
        /// <summary>
        /// Performs add, update, and delete operations on the provided entity lists by interacting with the specified DbSet.
        /// This method calls the AddOrUpdateRecords and DeleteRecords methods to handle the CRUD operations.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId (i.e., the entity must have an Id property).</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        public static void DbSet<T>(List<T> envSetupList, List<T> deletedList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            // This method orchestrates the add or update and delete operations in the database.
            // It first calls AddOrUpdateRecords to handle adding and updating the entities in the provided list.
            // Then, it calls DeleteRecords to handle the deletion of records based on the provided list.
            if (envSetupList != null) AddOrUpdateRecords(envSetupList, dbSet, idPropertyName);

            // After adding or updating records, the DeleteRecords method is called to remove entities 
            // that are marked for deletion from the database.
            if (deletedList != null) DeleteRecords(deletedList, dbSet);
        }
        /// <summary>
        /// Adds or updates records in the database based on the provided list of entities.
        /// It checks each entity in the list to see if it exists in the database (by matching the Id),
        /// and either updates the record if it exists or adds it if it's a new entity.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        private static void AddOrUpdateRecords<T>(List<T> envSetupList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            if (envSetupList == null || envSetupList.Count == 0)
                return; // No data to process, safe early return
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    var entityType = typeof(T);
                    var idProperty = entityType.GetProperty(idPropertyName);
                    if (idProperty == null)
                        throw new InvalidOperationException($"Type '{entityType.Name}' does not contain a property named '{idPropertyName}'.");
                    //// Disable change tracking for better performance during bulk operations
                    //dbContext.ChangeTracker.AutoDetectChangesEnabled = false;
                    // =====================================================================================================================
                    // 💡 FULL EXPLANATION: BULK UPSERT (UPDATE OR INSERT) USING ENTITY FRAMEWORK CORE (EF CORE)
                    //
                    // This block of code is designed to efficiently "upsert" a collection of items — that means:
                    //   🟢 If an item already exists in the database (based on its ID), we update its values.
                    //   🟢 If it doesn't exist, we add it as a new entry.
                    //
                    // WHY THIS IS AN EFFICIENT WAY:
                    // ---------------------------------------------------------
                    // 🔹 Instead of checking for the existence of each item one-by-one using a database call (which is slow),
                    //     we grab all relevant existing entries in one go by matching against all input IDs at once.
                    // 🔹 We store the fetched results in a Dictionary for instant lookup (like using a super-fast address book!)
                    // 🔹 This avoids the performance overhead of EF tracking and querying individually in loops.
                    // 🔹 Helps with thousands of records (bulk), and avoids common pitfalls like LINQ-to-Entities translation errors.
                    //
                    // WHEN TO USE THIS:
                    //   ✅ You are importing or syncing data in bulk (like from JSON, CSV, external system).
                    //   ✅ You want to avoid repeated database queries.
                    //   ✅ You want to update what's already in DB and add what's new — in one efficient go.
                    //
                    // =====================================================================================================================
                    // 🔢 STEP 1 — Prepare a list of all non-null and unique IDs from the incoming list of data (envSetupList).
                    //
                    // What is envSetupList?
                    //   ↪️ It's a list of items you want to save to the database. Each item has an ID property.
                    //
                    // Why we extract IDs first?
                    //   ↪️ Because we want to quickly check: "Is this ID already in the database?" without asking the database for each one.
                    //
                    // Why we use HashSet?
                    //   ↪️ Because HashSet has very fast lookup (O(1) time). Think of it like a "super-efficient yes/no" list.
                    //
                    // Why filter nulls?
                    //   ↪️ Because null IDs usually mean "new item" that hasn't been saved before — can't match to existing.
                    // =====================================================================================================================
                    var idsToCheck = envSetupList
                        .Select(x => x.Id)               // 📦 Grab the ID from every item in the incoming list
                        .Where(id => id != null)         // 🚫 Remove any null IDs (we can't find nulls in the database)
                        .ToHashSet();                    // ⚡ Convert to a HashSet for fast checking later
                    // =====================================================================================================================
                    // 🔍 STEP 2 — Query the database ONCE to get all existing records that match the IDs we collected.
                    //
                    // Why this is better:
                    //   ✅ We don't use a loop to ask the database again and again.
                    //   ✅ Instead of calling `.Find(id)` for every single item (which is slow), we do one query with `WHERE IN (...)`.
                    //   ✅ EF Core is smart — it will translate this into one optimized SQL query.
                    //
                    // Why convert to Dictionary?
                    //   ↪️ Dictionary gives you instant access to an item by ID — you don’t have to loop and search.
                    // =====================================================================================================================
                    var existingEntities = dbContext.Set<T>()                // 🔧 Tell EF Core: “Give me the full table of type T”
                        .Where(e => idsToCheck.Contains(e.Id))               // 🧪 Only get entries whose ID exists in our input list
                        .ToDictionary(e => e.Id);                            // 📒 Convert results to Dictionary keyed by ID for fast lookup
                    // =====================================================================================================================
                    // 🔄 STEP 3 — Loop through the input list and decide: "Should we update or insert?"
                    //
                    // 🔁 For every item in envSetupList:
                    //     🧠 If its ID exists in the `existingEntities` dictionary → it's already in DB → we update the values.
                    //     🌱 If not found → it's a new item → we insert it into the DB.
                    //
                    // ⚠️ Remember: EF tracks changes automatically, so this will be picked up when you call SaveChanges() later.
                    // =====================================================================================================================
                    foreach (var item in envSetupList)                             // 🌀 Go through each item one by one
                    {
                        if (item.Id != null &&                                     // ✅ Make sure the item has a non-null ID
                            existingEntities.TryGetValue(item.Id, out var dbItem)) // 🔎 Try to get the existing DB record with same ID
                        {
                            // ✅ UPDATE: Entity with same ID already exists in DB
                            // This line tells EF Core: "Update the database record to have the same values as 'item'"
                            dbContext.Entry(dbItem).CurrentValues.SetValues(item); // 🛠️ Copy all property values from 'item' → 'dbItem'
                        }
                        else
                        {
                            // ➕ INSERT: New entity (ID is null or not found in DB)
                            // This tells EF Core to insert this new item when SaveChanges() is called
                            dbContext.Set<T>().Add(item);                          // 🌱 Add the item as a new record to be inserted
                        }
                    }
                    // =====================================================================================================================
                    // ✅ FINAL NOTES (Why this is better than other methods)
                    //
                    // 🧵 Traditional methods like this are slow:
                    //      foreach (var item in list)
                    //      {
                    //          if (dbContext.Set<T>().Any(x => x.Id == item.Id))
                    //              Update();
                    //          else
                    //              Add();
                    //      }
                    //
                    // 🛑 Problems with above:
                    //     🚫 Each `Any()` call makes a database round-trip — very slow for 1000s of items.
                    //     🚫 It can cause translation errors if using reflection (`idProperty.GetValue(...)`) in LINQ-to-Entities.
                    //
                    // ✅ Our approach fixes this:
                    //     🔸 One efficient DB query (instead of thousands).
                    //     🔸 Fast memory lookup using Dictionary.
                    //     🔸 Works well for large-scale imports/updates.
                    //
                    // 🧼 Summary: Clean, scalable, and future-proof way of doing mass updates/inserts in EF Core.
                    //
                    // =====================================================================================================================
                    // SaveChanges persists all changes made in the context to the database.
                    // This includes adding new entities, updating existing entities, or deleting entities.
                    // All of the entities whose states have been changed (Added, Modified, or Deleted) will be saved to the database.

                    dbContext.SaveChanges();
                    // Re-enable change tracking if you need to continue working with dbContext later
                    dbContext.ChangeTracker.AutoDetectChangesEnabled = true;
                }
            }
            catch (DbUpdateException dbEx)
            {
                LogError($"Database update error in AddOrUpdateRecords<{typeof(T).Name}>: {dbEx.Message}", dbEx);
            }
            catch (InvalidOperationException invEx)
            {
                LogError($"Invalid operation in AddOrUpdateRecords<{typeof(T).Name}>: {invEx.Message}", invEx);
            }
            catch (Exception ex)
            {
                LogError($"Unexpected error in AddOrUpdateRecords<{typeof(T).Name}>: {ex.Message}", ex);
            }
        }
        /// <summary>
        /// Deletes records from the database that are present in the provided list of entities to be deleted.
        /// This method removes the entities from the DbSet and saves the changes to the database.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet representing the collection of entities in the database.</param>
        private static void DeleteRecords<T>(List<T> deletedList, DbSet<T> dbSet) where T : class, IHasId
        {
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    // We first filter out the records that have an Id of 0, because such records are not valid for deletion.
                    // We use LINQ's Where method to filter the deletedList and select only those items whose Id is not zero.
                    var idsToDelete = deletedList.Where(item => item.Id != 0).Select(item => item.Id).ToList();

                    // If there are any Ids to delete (i.e., if the list is not empty), we proceed with the deletion process.
                    if (idsToDelete.Any())
                    {
                        // RemoveRange removes all the entities in the DbSet that match any of the Ids in the idsToDelete list.
                        // This operation marks the entities for deletion, and when SaveChanges is called, 
                        // these entities will be removed from the database.
                        dbContext.Set<T>().RemoveRange(dbSet.Where(item => idsToDelete.Contains(item.Id)));

                        // SaveChanges commits the changes made to the DbContext, which in this case is deleting the entities from the database.
                        dbContext.SaveChanges();
                    }
                }
            }
            catch (DbUpdateException dbEx)
            {
                // Handle issues like foreign key constraint violations
                Console.Error.WriteLine($"[ERROR] Database update failed: {dbEx.Message}");
            }
            catch (InvalidOperationException invEx)
            {
                // Handle invalid operations such as null DbSets or disposed contexts
                Console.Error.WriteLine($"[ERROR] Invalid operation: {invEx.Message}");
            }
            catch (Exception ex)
            {
                // Catch any unexpected errors
                Console.Error.WriteLine($"[ERROR] An unexpected error occurred: {ex.Message}");
            }
        }
    }
    #endregion
    /// <summary>
    /// The <see cref="SqlitePragmaInterceptor"/> class is an implementation of the <see cref="IDbConnectionInterceptor"/> interface
    /// that is used to intercept database connection events specifically for SQLite connections. This class is responsible for
    /// executing certain commands or settings on the SQLite connection as part of its lifecycle, ensuring the connection is properly
    /// configured when it is opened.
    ///
    /// In this case, the <see cref="SqlitePragmaInterceptor"/> is focused on configuring the SQLite database's journaling behavior
    /// by executing the <c>PRAGMA journal_mode = DELETE;</c> command each time a connection to the SQLite database is opened. This command
    /// changes the journaling mode of the SQLite database to "DELETE," which determines how transactions are logged and committed.
    /// Specifically, in DELETE mode, transaction logs are written to disk, but once the transaction completes, the log file is deleted,
    /// making this mode more space-efficient for certain types of transactions, though it might have a slight performance trade-off
    /// due to frequent log file deletions.
    ///
    /// Key responsibilities of the <see cref="SqlitePragmaInterceptor"/> include:
    /// 
    /// 1. **Connection Event Handling**:
    ///    The class listens to the connection lifecycle events, specifically the "opened" event, through the implementation of the
    ///    <see cref="IDbConnectionInterceptor"/> interface. When a connection is opened, the `ConnectionOpenedAsync` method is triggered,
    ///    where custom logic can be executed on the connection. In this case, it runs a SQL command on the SQLite connection to configure
    ///    the journaling mode.
    ///    
    /// 2. **Configuring SQLite PRAGMA Settings**:
    ///    The main action performed in this class is setting the `journal_mode` for the SQLite connection using a PRAGMA command. PRAGMA
    ///    commands are special instructions to configure the behavior of SQLite connections. The `journal_mode = DELETE;` command is
    ///    used to set the journal mode to "DELETE," ensuring that transaction logs are deleted after a transaction is committed. This mode
    ///    can be helpful for reducing disk usage by eliminating old transaction logs, but it may not be the best option for all use cases.
    /// 
    /// 3. **Asynchronous Execution**:
    ///    The method `ConnectionOpenedAsync` is asynchronous, allowing the PRAGMA command to be executed without blocking the calling thread.
    ///    This ensures that the application remains responsive while the command is being executed, especially in scenarios where there are
    ///    multiple database connections or concurrent operations. It uses `ExecuteNonQueryAsync` to execute the SQL command asynchronously.
    ///    
    /// 4. **Cancellation Support**:
    ///    The method accepts a <see cref="CancellationToken"/> parameter, which provides support for cancelling the command execution if
    ///    necessary. This is particularly useful in scenarios where the database connection might be closed or the operation needs to be
    ///    aborted before completion, allowing the application to handle such cases gracefully.
    ///    
    /// 5. **SQLite-Specific Command Execution**:
    ///    The command to change the journal mode is executed only if the connection is of type `SqliteConnection`. This ensures that the
    ///    specific SQL command is only run on SQLite connections, avoiding errors that could occur if it were attempted on other database types.
    /// 
    /// 6. **Extending Database Configuration**:
    ///    The <see cref="SqlitePragmaInterceptor"/> class can easily be extended or modified to include additional PRAGMA commands or custom
    ///    logic for other SQLite-specific configurations, such as setting foreign key constraints, cache size, or timeout settings. This
    ///    allows for more control over the SQLite database's behavior at the connection level.
    ///    
    /// In summary, the <see cref="SqlitePragmaInterceptor"/> class provides a way to configure specific SQLite settings automatically
    /// whenever a connection is opened, ensuring that the database is configured in a consistent and controlled manner. This is particularly
    /// useful for managing database configurations that must be set at runtime, such as journaling behavior, without requiring manual intervention.
    /// </summary>
    public class SqlitePragmaInterceptor : IDbConnectionInterceptor
    {
        /// <summary>
        /// Handles the event when a connection is opened. This method is triggered when the database connection is established,
        /// and it is used to configure the SQLite database by executing specific PRAGMA commands on the connection.
        /// In this case, it executes the PRAGMA command to set the journal mode to DELETE, which is used to manage how SQLite
        /// handles transaction logs and improves performance in certain scenarios.
        /// </summary>
        /// <param name="connection">The database connection that was opened. This should be of type <see cref="SqliteConnection"/>.</param>
        /// <param name="eventData">Contains additional data about the connection event, but is not used in this method.</param>
        /// <param name="cancellationToken">The cancellation token that can be used to cancel the operation. This allows for graceful
        /// cancellation if the operation needs to be aborted (e.g., if the connection is closed or if the operation is taking too long).</param>
        /// <returns>A <see cref="Task"/> representing the asynchronous operation. The task is completed once the PRAGMA command has
        /// been executed, allowing the calling thread to continue without blocking.</returns>
        public async Task ConnectionOpenedAsync(DbConnection connection, ConnectionEventData eventData, CancellationToken cancellationToken = default)
        {
            // Ensure that the connection is of type SqliteConnection before attempting to execute any SQLite-specific commands.
            if (connection is SqliteConnection sqliteConnection)
            {
                // Create a new command object that will be executed on the SQLite connection.
                using var command = sqliteConnection.CreateCommand();

                // Set the command text to a PRAGMA statement that configures the journal mode to DELETE.
                // This command tells SQLite to delete the transaction log after a commit, which helps conserve disk space.
                command.CommandText = "PRAGMA journal_mode = DELETE;";

                // Asynchronously execute the command and wait for it to complete.
                // This is done in a non-blocking manner to avoid blocking the main thread, ensuring responsiveness.
                await command.ExecuteNonQueryAsync(cancellationToken);
            }
        }
    }
    /// <summary>
    /// The <c>BeamHelper</c> class is a static utility class designed to manage and manipulate beam elements within the application. 
    /// This class is responsible for handling various operations related to beams (represented by <c>Rectangle</c> objects) 
    /// such as creating, updating, and displaying beams on a <c>Canvas</c> in a WPF-based UI. It also facilitates the manipulation 
    /// of beam properties like size, position, and label, while keeping track of the selected and newly created beams. 
    /// Additionally, it supports user interactions such as drag-and-drop functionality and storing the beam data in JSON format. 
    /// The class is designed to be used globally across the application since all methods and fields are static and can be accessed
    /// without the need for creating an instance of the class.
    ///
    /// Key Responsibilities:
    /// 1. **Beam Creation and Management**: 
    ///    - It manages a collection of beams as <c>Rectangle</c> objects, with the ability to create new beams and add them to the UI.
    ///    - It handles setting properties like width, height, and position of beams, including updating these properties dynamically.
    ///    - The class also facilitates beam-specific label and textbox management using dictionaries that link beams to <c>TextBlock</c> 
    ///      and <c>TextBox</c> controls for display and editing.
    ///
    /// 2. **User Interaction (Dragging and Selection)**: 
    ///    - The class tracks user interactions such as clicking and dragging beams, enabling drag-and-drop functionality within the canvas.
    ///    - It maintains the state of the currently selected beam, which can be manipulated by the user.
    ///    - The class also keeps track of mouse offsets and initial positions to allow smooth movement of the beams during drag operations.
    ///
    /// 3. **Beam Data Persistence**: 
    ///    - It provides functionality to generate unique IDs for beams, allowing each beam to be individually identified.
    ///    - Beam data is serialized to and deserialized from a JSON file, ensuring that beam information persists across application runs.
    ///    - A method to add new beams into the JSON file is included, along with functionality to update the stored beam data with new 
    ///      information about beams.
    ///
    /// 4. **Properties and Variables**: 
    ///    - The class contains various fields that store information related to the beams and the canvas, such as the beam's position,
    ///      scaling factor, label position, and maximum allowable length.
    ///    - It also includes flags for tracking whether a beam is currently being dragged, and it has event handlers for tracking changes
    ///      to text inputs related to beam properties (such as width and height).
    ///
    /// 5. **Event Handling**: 
    ///    - The <c>TextBoxChanged</c> event is used to monitor and react to changes in the text fields associated with beam properties.
    ///    - This event handler allows for dynamic updating of beam attributes when the user modifies them through the UI.
    ///
    /// Static Fields and Their Purpose:
    /// - **viewModel**: Holds the ViewModel for managing the application's data and logic. It allows the <c>BeamHelper</c> class to 
    ///   interact with and update the data displayed on the UI.
    /// - **_beamCanvas**: The Canvas element on which beams are drawn and manipulated.
    /// - **newBeams**: A collection of newly created beams, represented as <c>Rectangle</c> objects.
    /// - **newLines**: Stores lines that may represent connections or other visual elements between beams.
    /// - **beamLabels** and **beamTextBoxs**: Dictionaries that map beams (Rectangles) to their associated labels (TextBlock) 
    ///   and textboxes (TextBox) for user interaction.
    /// - **isDragging**: A flag indicating whether a beam is currently being dragged.
    /// - **selectedBeam**: Stores the reference to the beam that is currently selected for manipulation.
    /// - **topPosition**, **leftPosition**: Represent the top and left positions of the selected beam on the canvas.
    /// - **mouseOffset**: Tracks the mouse offset relative to the beam when dragging, ensuring proper positioning of the beam during the drag.
    /// - **Factor**: A scaling factor used for resizing or transforming beams.
    /// - **LengthMax**: The maximum allowed length for beams.
    /// - **GroupID**: Represents a unique identifier for grouping beams together.
    /// - **labelXPosition**: Defines the horizontal position for placing labels relative to the beams.
    /// - **TextBoxChanged**: An event handler that reacts to changes in the text input fields associated with beams.
    ///
    /// Overall, the <c>BeamHelper</c> class provides the core functionality for managing, interacting with, and storing beam-related data 
    /// in a WPF application. It encapsulates the logic for creating, modifying, and persisting beam objects and provides methods for 
    /// tracking user interactions with the UI. By maintaining static fields and methods, this class serves as a central utility that can
    /// be used globally across the application, without the need for instantiation.
    /// </summary>
    public static class BeamHelper
    {
        public static readonly SemaphoreSlim _clickLock = new SemaphoreSlim(1, 1);
        public static List<EnvKoukanBeamModel> BeamData { get; set; } = new();
        // ViewModel: Stores the ViewModel instance for the application. 
        // The ViewModel is typically used to manage the application's data and logic.
        // By using 'dynamic', it can hold any type of data, allowing for flexibility in what it stores. 
        public static dynamic viewModel;

        // _beamCanvas: Holds the reference to the Canvas UI element in which the beams (Rectangles) and lines are drawn.
        // The Canvas is a container in WPF that allows for absolute positioning of child elements (like Rectangles and Lines).
        public static Canvas _beamCanvas;

        // TargetBeamID: Stores the ID of the target beam that is currently being manipulated or selected.
        // This helps in identifying and applying actions like move, delete, or rotate to the specific beam.
        public static int TargetBeamID;

        // Spec: Holds the specification (spec) of the beam. This could represent the material, type, or other properties of the beam.
        // This field might be used for categorizing or filtering beams based on their spec.
        public static string Spec;

        // newBeam: Represents a single beam as a Rectangle object. This is used as a placeholder for a beam that is being created.
        // The Rectangle object can be drawn on the canvas and manipulated (e.g., moved, resized).
        public static Rectangle newBeam;

        // newBeams: A list of all the beams (represented as Rectangle objects) created in the application.
        // This list helps in managing multiple beams, performing batch operations, or iterating through them.
        public static List<Rectangle> newBeams;

        // newLines: A list of all the lines (represented as Line objects) in the application.
        // These lines might be used as connectors between beams or for other graphical purposes.
        public static List<Line> newLines;

        // beamLabels: A dictionary that maps each Rectangle (beam) to its associated TextBlock (label).
        // The TextBlock could be used to display information like the beam's ID or label text.
        public static Dictionary<Rectangle, TextBlock> beamLabels;

        // beamTextBoxs: A dictionary that maps each Rectangle (beam) to its associated TextBox for editing beam properties.
        // This allows for the dynamic editing of beam properties such as width, height, and other attributes.
        public static Dictionary<Rectangle, TextBox> beamTextBoxs;

        // isDragging: A flag that indicates whether a beam is currently being dragged.
        // This is used to determine if drag events should be handled for the beams.
        public static bool isDragging = false;

        // clickPosition: Stores the initial position of the mouse when the drag begins.
        // This is used to calculate the displacement of the beam when dragging.
        public static Point clickPosition;

        // selectedBeam: Stores the reference to the currently selected beam (Rectangle) being manipulated.
        // This is useful for identifying which beam is currently selected and being interacted with.
        public static Rectangle selectedBeam;

        // topPosition: Stores the current top position (Y-coordinate) of the selected beam.
        // This is used for positioning the beam when rendering or moving it.
        public static double topPosition;

        // leftPosition: Stores the current left position (X-coordinate) of the selected beam.
        // This is used for positioning the beam when rendering or moving it.
        public static double leftPosition;

        // mouseOffset: Stores the initial mouse offset from the beam when dragging starts.
        // This helps calculate the new position of the beam as the mouse moves.
        public static Point mouseOffset;

        // initialTop: Stores the initial top position of the beam when dragging starts.
        // This is used to maintain the correct position of the beam relative to the mouse movements during drag.
        public static double initialTop;

        // Factor: A scaling factor used for resizing the beam or performing other transformations on the beam's properties.
        public static double Factor;
        public static string Label;

        // LengthMax: Stores the maximum allowed length for beams. This could be used to limit the beam's size.
        public static double LengthMax;
        public static double LengthMin;

        // GroupID: Stores the group ID for the beam. This could be used for grouping beams together for batch operations or categorization.
        public static long GroupID;

        // labelXPosition: Stores the X-position for placing the beam's label relative to the beam.
        // This helps ensure that labels are positioned correctly in relation to their respective beams.
        public static double labelXPosition = 0;

        // TextBoxChanged: Event handler for text changes in the TextBox associated with the beam.
        // This event is triggered whenever the text inside a TextBox (associated with a beam) is modified.
        public static event TextChangedEventHandler TextBoxChanged;

        /// <summary>
        /// Static constructor for the BeamHelper class.
        /// The static constructor is called once, when the class is first referenced or instantiated,
        /// to initialize static fields that are shared across all instances of the class.
        /// </summary>
        static BeamHelper()
        {
            // Step 1: Initialize beamLabels as a new Dictionary object that maps a Rectangle (beam) to a TextBlock (label).
            // This dictionary will store the mapping of each beam (represented as a Rectangle) to its corresponding label (TextBlock).
            // The dictionary will be useful for quickly retrieving the label of any given beam when needed.
            beamLabels = new Dictionary<Rectangle, TextBlock>();

            // Step 2: Initialize beamTextBoxs as a new Dictionary object that maps a Rectangle (beam) to a TextBox.
            // This dictionary will store mappings of each beam (represented as a Rectangle) to a TextBox,
            // allowing you to dynamically interact with each beam (e.g., to input text or retrieve data).
            beamTextBoxs = new Dictionary<Rectangle, TextBox>();

            // Step 3: Initialize newBeams as a new List of Rectangle objects.
            // This list will store all the beams (Rectangles) that are created and need to be tracked.
            // The list helps in managing and updating beams by maintaining a collection of all beam elements.
            newBeams = new List<Rectangle>();

            // Step 4: Initialize newLines as a new List of Line objects.
            // This list is used to store lines (which may represent beam connectors, boundaries, or other elements).
            // Just like newBeams, it will help in managing and interacting with the lines drawn on the canvas.
            newLines = new List<Line>();
        }

        /// <summary>
        /// Clears all existing beams and their associated labels from the canvas and helper lists.
        /// </summary>
        public static async Task ClearExistingBeams(Canvas beamCanvas)
        {
            foreach (var beam in newBeams.ToList())
            {
                if (BeamHelper.beamLabels.TryGetValue(beam, out TextBlock label))
                {
                    beamCanvas.Children.Remove(label);
                    BeamHelper.beamLabels.Remove(beam);
                }

                beamCanvas.Children.Remove(beam);
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
            newBeams.Clear();
        }

        public static async Task ClearAllBeams()
        {
            if (_beamCanvas == null) return;

            var elementsToRemove = _beamCanvas.Children
                .OfType<UIElement>()
                .Where(el => el is Rectangle || el is TextBlock || el is Line)
                .ToList();

            foreach (var el in elementsToRemove)
            {
                _beamCanvas.Children.Remove(el);
            }
        }
        /// <summary>
        /// Initializes the beam canvas by assigning it to the static _beamCanvas field.
        /// This method is used to set up the reference to the canvas where beams and related objects will be drawn.
        /// </summary>
        /// <param name="beamCanvas">
        /// The Canvas object that will be used for drawing beams.
        /// This parameter is passed into the method and assigned to the static _beamCanvas field.
        /// </param>
        public static void Initialize(Canvas beamCanvas)
        {
            // Step 1: Set the static _beamCanvas field to the passed Canvas object.
            // This ensures that the Canvas is accessible globally within the class, allowing other methods
            // to interact with the Canvas without needing to pass it around as a parameter.
            _beamCanvas = beamCanvas;

            // The canvas can now be used to add and position elements such as beams, labels, and other UI components.
        }

        
        public static string ExtractBeamLabel(string input)
        {
            if (string.IsNullOrWhiteSpace(input))
                return string.Empty;

            string result;

            if (char.IsDigit(input[0]))
            {
                // Case: starts with number, match number + Kanji
                result = Regex.Match(input, @"(\d*\.?\d+[\u4e00-\u9fff]+)").Value.Trim();
            }
            else
            {
                // Case: starts with Kanji, match Kanji before number
                result = Regex.Match(input, @"([^\d]+(?:\d*[\u4e00-\u9fff]+)*)").Value.Trim();
            }

            return string.IsNullOrEmpty(result) ? input : result;
        }

        public static string FormatLabel(string labelText, double gap, double selectedItemWidth)
        {
            double gapInMeters = gap > selectedItemWidth
                ? selectedItemWidth / 1000.0
                : gap / 1000.0;

            string format = gapInMeters % 1 == 0 ? "F0" : "F2";
            return $"{labelText} {gapInMeters.ToString(format)} m";
        }



        /// <summary>
        /// Generates a unique integer ID based on the current UTC timestamp.
        /// This ID is derived from the number of milliseconds that have passed since Unix epoch (January 1, 1970).
        /// The method ensures that the ID is always a positive number by taking the absolute value.
        /// </summary>
        /// <returns>
        /// A unique integer ID based on the current timestamp, in milliseconds.
        /// The value is guaranteed to be positive by taking the absolute value of the timestamp.
        /// </returns>
        private static int GenerateUniqueId()
        {
            // Step 1: Get the current UTC timestamp in milliseconds since the Unix epoch.
            // The 'DateTimeOffset.UtcNow' retrieves the current UTC time.
            // The 'ToUnixTimeMilliseconds' method converts this time to the number of milliseconds that have passed
            // since the Unix epoch (January 1, 1970).
            // This gives us a large integer value that increases with time.
            long currentTimestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

            // Step 2: Convert the timestamp to an integer and take the absolute value to ensure a positive number.
            // Since the timestamp in milliseconds could potentially overflow the range of an integer type,
            // we use 'Math.Abs' to ensure that the result is a positive integer.
            // The casting of the long timestamp to an int ensures that the value fits into the range of integers.
            // If the timestamp is too large, it will be truncated when casting to an int.
            return Math.Abs((int)currentTimestamp);
        }

        /// <summary>
        /// Asynchronously loads beam items from a JSON source and stores them in the view model's observable collection.
        /// This method uses a generic type parameter to handle different types of beam data (or other data structures).
        /// </summary>
        /// <typeparam name="T">
        /// The generic type parameter 'T' represents the type of items being loaded from the JSON source.
        /// The method expects a class type (denoted by the constraint 'new()'), which allows creating instances of 'T'.
        /// </typeparam>
        public static async Task LoadBeamItemAsync<T>() where T : new()
        {
            // Step 1: Fetch the data asynchronously from the view model.
            // The method 'GetJsonDataAsync<T>()' is called to retrieve the data from a JSON source (likely a file or API).
            // This method is expected to return a list of items of type 'T'.
            var items = await viewModel.GetJsonDataAsync<T>();

            // Step 2: Convert the fetched data to an ObservableCollection.
            // An ObservableCollection is used to ensure that the data is bindable and will notify the UI when the collection changes.
            // This is particularly useful in WPF applications, where UI elements (such as a DataGrid or ListView) are bound to collections.
            viewModel.JsonItems = new ObservableCollection<T>(items);
        }

        /// <summary>
        /// Inserts new beam data into a JSON file. The method generates a unique ID for the new beam, creates an entry for the beam
        /// containing its properties (such as position, label, dimensions, and delete status), and appends this entry to the 
        /// existing data in the JSON file. If the file doesn't exist or contains no data, it initializes a new list to hold the 
        /// data. The method also handles various exceptions related to file access and JSON parsing to ensure smooth operation.
        /// </summary>
        /// <param name="newTopPosition">
        /// The 'newTopPosition' parameter represents the vertical position of the beam (in the Canvas or coordinate system).
        /// It is used when creating the new beam data to record its position relative to the container (e.g., Canvas).
        /// </param>
        /// <param name="leftPosition">
        /// The 'leftPosition' parameter represents the horizontal position of the beam in the Canvas or coordinate system.
        /// This value helps position the new beam correctly within the user interface.
        /// </param>
        /// <param name="labelText">
        /// The 'labelText' parameter represents the label or text associated with the beam. This label is stored in the data entry 
        /// so that it can be displayed or referenced later.
        /// </param>
        /// <remarks>
        /// The method generates a unique ID for each beam (for instance, by using the current timestamp or an incrementing value). 
        /// It then reads the current data from the JSON file (if it exists), appends the new beam data to this list, and updates 
        /// the file with the new data. The method includes several error-handling blocks for reading the file, deserializing the 
        /// data, and writing back to the file, ensuring that the process completes smoothly even if exceptions are encountered.
        /// </remarks>
        public static void InsertBeamDataIntoJsonFile(
            double newTopPosition,
            double leftPosition,
            string labelText
        )
        {
            // Step 1: Generate a unique ID for the new beam.
            // A unique ID is required to identify each new beam entry. 
            // This is essential for distinguishing individual beams when storing and retrieving data.
            // Here, GenerateUniqueId is assumed to create a unique identifier, 
            // possibly based on the current timestamp or an incremented counter.
            int newId = GenerateUniqueId();

            // Step 2: Create the new beam data entry.
            // A new anonymous object is created to represent the beam data.
            // This object contains all the necessary information about the beam: its ID, title, group ID, specification, factor,
            // label, dimensions, positions, and deletion status. The 'Label' is passed from the method's argument 'labelText'.
            // The 'Deleteable' field is hardcoded as '1', indicating that the beam can be deleted.
            var newBeamData = new
            {
                Id = newId,                   // The unique ID generated for the beam.
                Title = "Beam",               // Title or type of the object being inserted (a Beam).
                GroupId = GroupID,            // The group ID this beam belongs to (this might be predefined elsewhere).
                Spec = Spec,                  // Specification details about the beam (presumably defined elsewhere in the code).
                Factor = Factor,              // The factor associated with the beam (likely a scaling factor for width/height).
                Label = labelText,            // The label for the beam, passed as an argument.
                Width = newBeam.Width,        // The width of the new beam, taken from the 'newBeam' rectangle.
                Height = newBeam.Height,      // The height of the new beam, taken from the 'newBeam' rectangle.
                LeftPosition = leftPosition,  // The left position of the beam, passed as an argument.
                TopPosition = newTopPosition, // The top position of the beam, passed as an argument.
                Deleteable = 1                // A flag indicating if the beam can be deleted (1 means it can).
            };

            // Step 3: Read the current data from the JSON file.
            // If the JSON file exists, its data will be read and stored into 'currentData'.
            // If the file does not exist, a new empty list will be created.
            List<dynamic> currentData = new List<dynamic>();

            try
            {
                // Step 3.1: Check if the file exists.
                if (File.Exists(viewModel.tempJsonFile))
                {
                    // Step 3.2: If the file exists, read its content using StreamReader.
                    string jsonData;
                    using (var reader = new StreamReader(viewModel.tempJsonFile, Encoding.UTF8))
                    {
                        // Read the entire content of the JSON file.
                        jsonData = reader.ReadToEnd();
                    }

                    // Step 3.3: Deserialize the JSON content into a list of dynamic objects.
                    // If the content cannot be deserialized, the 'currentData' list will default to a new empty list.
                    currentData = JsonConvert.DeserializeObject<List<dynamic>>(jsonData) ?? new List<dynamic>();
                }
                else
                {
                    // If the file doesn't exist, initialize 'currentData' as an empty list.
                    currentData = new List<dynamic>();
                }
            }
            catch (IOException ex)
            {
                // Handle file access issues such as the file being in use or inaccessible.
                Console.WriteLine($"Error reading file: {ex.Message}");
            }
            catch (JsonException ex)
            {
                // Handle any errors related to deserializing the JSON data (invalid format, missing fields, etc.).
                Console.WriteLine($"Error deserializing JSON: {ex.Message}");
            }
            catch (Exception ex)
            {
                // A general exception handler for any other issues that might arise.
                // This will catch unexpected errors that don't fall into the above categories.
                Console.WriteLine($"Unexpected error: {ex.Message}");
            }

            // Step 4: Add the new beam data to the current data list.
            // After reading the current data, the new beam data is appended to this list.
            currentData.Add(newBeamData);

            // Step 5: Update the JSON file with the new list of beam data.
            // The method 'UpdateJsonFile' is called to save the modified list (including the new beam entry) back to the JSON file.
            viewModel.UpdateJsonFile(currentData);

            // Step 6: Update the target beam ID.
            // The unique ID generated for the new beam is stored in 'TargetBeamID'.
            // This could be used later for operations that reference this specific beam by its ID.
            TargetBeamID = newId;
        }

        /// <summary>
        /// This method is responsible for setting the width of the beam (represented by a Rectangle) using a multi-binding approach. 
        /// The width of the beam is dynamically determined by binding to multiple sources of data: the beam's length and a factor 
        /// that can modify the width. This binding allows the width to be automatically updated when any of the bound properties change, 
        /// enabling flexible and responsive behavior in the user interface.
        /// </summary>
        /// <param name="beam">
        /// The 'beam' parameter is the rectangle (beam) whose width is being dynamically set using a multi-binding approach. 
        /// This parameter is required so the method can apply the binding to the 'Width' property of the 'beam' rectangle. 
        /// The beam's width will be updated based on the values from the data sources (e.g., BeamLength and Factor).
        /// </param>
        /// <param name="width">
        /// The 'width' parameter is the fallback value for the beam's width, used in case the binding fails to provide a value. 
        /// This value is applied to the width of the beam when the binding data source is unavailable or if the data is null.
        /// The 'width' is passed to the 'BeamLengthBinding' as the fallback value, ensuring the beam always has a valid width.
        /// </param>
        /// <param name="factor">
        /// The 'factor' parameter is used to represent a scaling factor that will influence the width of the beam. 
        /// The 'factor' is bound to the beam's width property, allowing it to dynamically modify the beam's width based on its value.
        /// The factor value can be used to scale the width of the beam, providing flexibility for different beam sizes.
        /// </param>
        /// <remarks>
        /// The method utilizes a 'MultiBinding' to bind both the beam's length ('PotatoBeam') and the scaling factor ('Factor') 
        /// to the beam's width property. A custom converter, 'DivisionMultiConverterHelper', is used to combine these values and 
        /// compute the resulting width for the beam. The multi-binding ensures that the beam’s width is updated whenever either 
        /// of the bound properties (BeamLength or Factor) change, keeping the beam's width in sync with the underlying data.
        /// </remarks>
        public static void SetBeamWidthBinding(Rectangle beam, double width, double factor)
        {
            // Step 1: Initialize the MultiBinding.
            // MultiBinding allows binding multiple data sources to a single property. In this case, the property being 
            // bound is the width of the 'beam'. The MultiBinding instance 'widthBinding' will hold the bindings 
            // to the beam's length ('PotatoBeam') and the factor ('Factor'). 
            // A converter (DivisionMultiConverterHelper) is used to process the values and calculate the final width.
            MultiBinding widthBinding = new MultiBinding
            {
                // A custom converter that processes multiple binding values and combines them into one result.
                // In this case, the 'DivisionMultiConverterHelper' is likely performing a division or 
                // calculation to compute the width based on the 'PotatoBeam' and 'Factor' values.
                Converter = new DivisionMultiConverterHelper()
            };

            // Step 2: Define the first binding (Beam Length).
            // The first binding binds to the 'PotatoBeam' property. The 'PotatoBeam' property likely represents the 
            // length of the beam, or some other data source that defines how long the beam is. The 'FallbackValue' 
            // ensures that a valid width is used if the 'PotatoBeam' property is unavailable or null.
            Binding BeamLengthBinding = new Binding("PotatoBeam")
            {
                // Set the fallback value in case the 'PotatoBeam' property is null or missing.
                FallbackValue = width, // Use the method's 'width' parameter as a fallback.
                Mode = BindingMode.OneWay // Set the binding mode to OneWay, meaning it will only update the target property.
            };

            // Step 3: Define the second binding (Factor).
            // The second binding binds to the 'Factor' property, which is used as a scaling factor to adjust the width of the beam.
            // Like the first binding, it also uses a fallback value (provided by the 'factor' parameter).
            Binding factorBinding = new Binding("Factor")
            {
                // Set the fallback value in case the 'Factor' property is null or unavailable.
                FallbackValue = factor, // Use the method's 'factor' parameter as the fallback value.
                Mode = BindingMode.OneWay // OneWay binding, meaning only the target will be updated.
            };

            // Step 4: Add bindings to the MultiBinding.
            // Both the 'BeamLengthBinding' and 'factorBinding' are added to the 'MultiBinding' object. This means that 
            // both properties (Beam Length and Factor) will influence the width of the beam, with the custom converter 
            // combining the values and calculating the final width.
            widthBinding.Bindings.Add(BeamLengthBinding); // Add the beam length binding.
            widthBinding.Bindings.Add(factorBinding);     // Add the factor binding.

            // Step 5: Apply the binding to the beam's width.
            // The final step is to apply the MultiBinding to the 'Width' property of the 'beam'. 
            // This ensures that the beam’s width is updated automatically whenever any of the bound properties change, 
            // keeping the UI in sync with the underlying data.
            BindingOperations.SetBinding(beam, Rectangle.WidthProperty, widthBinding); // Apply the MultiBinding to the beam's width.
        }

        /// <summary>
        /// This method is designed to create a beam (represented as a rectangle) and associate a label with it, 
        /// positioning the beam on the canvas with the provided parameters. It allows for optional insertion 
        /// of beam data into a JSON file. The method sets various properties of the beam such as size, position, 
        /// and additional visual elements like labels. Additionally, it attaches mouse event handlers for interaction 
        /// and ensures the beam is added to the canvas for rendering. This method is asynchronous, meaning it can handle 
        /// operations in the background without blocking the main thread.
        /// </summary>
        /// <param name="id">
        /// The 'id' parameter represents a unique identifier for the beam. This value is used when creating the beam's label 
        /// and can also be used for further processing, such as storing in a database or associating with other beam-related data.
        /// </param>
        /// <param name="leftPosition">
        /// The 'leftPosition' parameter defines the horizontal placement of the beam on the canvas. The position is measured 
        /// from the left edge of the canvas, and this value controls where the top-left corner of the beam will be positioned 
        /// on the X-axis of the canvas.
        /// </param>
        /// <param name="topPosition">
        /// The 'topPosition' parameter specifies the vertical position of the beam on the canvas. This is the Y-coordinate 
        /// for the top-left corner of the beam, and it controls how far the beam is placed from the top edge of the canvas.
        /// </param>
        /// <param name="width">
        /// This parameter defines the width (horizontal size) of the beam. The width determines how far the beam extends 
        /// from the left to the right side along the X-axis, and it is a key property in shaping the beam’s visual size on the canvas.
        /// </param>
        /// <param name="height">
        /// The 'height' parameter defines the vertical size of the beam. The height determines the beam's span along the Y-axis,
        /// controlling how tall the beam appears on the canvas. It adjusts the beam’s visual appearance in terms of height.
        /// </param>
        /// <param name="factor">
        /// The 'factor' parameter is used to influence the width of the beam dynamically, potentially applying scaling or 
        /// other transformations based on the provided factor. This value could be used to adjust the beam’s width in 
        /// conjunction with other properties or data sources.
        /// </param>
        /// <param name="label">
        /// The 'label' parameter represents the text that will be displayed as the label for the beam. It is used to create 
        /// a visual label attached to the beam, providing information or identification associated with the beam on the canvas.
        /// </param>
        /// <param name="deleteable">
        /// The 'deleteable' parameter is an integer value that determines whether the beam is deletable. If the value is 
        /// '1', it means the beam can be deleted; otherwise, it remains static. This allows for dynamic management of beams.
        /// </param>
        /// <param name="insertToJson">
        /// The 'insertToJson' parameter is a boolean that indicates whether the beam data should be inserted into a JSON file. 
        /// If set to 'true', the method will perform an asynchronous operation to save the beam's position and label into the JSON file.
        /// </param>
        /// <returns>
        /// This method is asynchronous (returns a Task) and does not return any data. The task allows for non-blocking behavior 
        /// while performing operations like inserting beam data into a JSON file in the background.
        /// </returns>
        public static async Task CreateBeamAsync(
            long id,
            double leftPosition,
            double topPosition,
            double width,
            double height,
            double factor,
            string label,
            int deleteable,
            bool insertToJson = false)
        {
            // Step 1: Create a new beam (rectangle).
            // The 'CreateBeam' function is responsible for creating a new beam (represented as a rectangle) 
            // with the provided 'deleteable' status and a default gray color. The color can be customized, 
            // and the beam's deleteability is controlled by the 'deleteable' parameter, which is converted to a boolean.
            // The 'newBeam' object is initialized using the 'CreateBeam' helper function.
            newBeam = CreateBeam(Convert.ToBoolean(deleteable), System.Windows.Media.Brushes.Gray);

            // Step 2: Set the scaling factor for the beam.
            // This step calls a helper function 'RectangleHelpers.SetFactor' to apply the scaling factor to the beam. 
            // The factor influences the visual appearance of the beam, such as its width or other properties.
            // The factor is set to '1' in this case, which likely means that no scaling is applied by default.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the scaling factor to 1 (no scaling applied by default).

            // Step 3: Add the newly created beam to the list of beams.
            // The new beam is added to the global list (or collection) of beams called 'newBeams'. 
            // This ensures that the beam is tracked and can be referenced for further operations, such as deletion or updating.
            newBeams.Add(newBeam);

            // Step 4: Set the width of the new beam using a multi-binding approach.
            // The 'SetBeamWidthBinding' function is responsible for setting the width of the beam. 
            // The function uses multi-binding, possibly binding the width to different sources of data. 
            // The 'width' is the user-defined size for the beam, and 'factor' may influence the width adjustment.
            SetBeamWidthBinding(newBeam, width, factor);

            // Step 5: Set the position of the new beam on the canvas.
            // The beam's position on the X-axis (leftPosition) and Y-axis (topPosition) are set using the 'Canvas.SetLeft' 
            // and 'Canvas.SetTop' functions. These functions place the beam in the appropriate location on the canvas.
            Canvas.SetLeft(newBeam, leftPosition); // Set the horizontal (X) position of the beam on the canvas.
            Canvas.SetTop(newBeam, topPosition);   // Set the vertical (Y) position of the beam on the canvas.

            ///<summary>
            /// Beam Label Settings
            ///</summary>
            // Step 6: Create and position the label for the beam.
            // A label is created for the beam using the 'CreateBeamLabel' helper function. The label is associated with the 
            // beam and displays the 'id' as part of its text. This label is used for identifying the beam on the canvas.
            TextBlock beamLabel = CreateBeamLabel(id); // Create a label for the beam using the beam's unique 'id'.

            // Step 7: Set label properties.
            // The 'SetBeamLabelProperties' function is used to configure the properties of the beam's label, such as text alignment, 
            // font size, positioning, and any other visual properties. This function ensures that the label is positioned and formatted 
            // correctly relative to the beam's position.
            SetBeamLabelProperties(label, beamLabel, newBeam, leftPosition, topPosition, width, factor);

            // Step 8: Set the width and height of the beam.
            // The 'newBeam.Width' and 'newBeam.Height' properties are set to the provided 'width' and 'height' parameters, 
            // defining the size of the beam. These properties are used to visually size the beam on the canvas.
            newBeam.Width = width;   // Set the width of the beam.
            newBeam.Height = height; // Set the height of the beam.

            // Step 9: Attach event handlers to the beam.
            // The 'AttachBeamEventHandlers' function is used to attach mouse event handlers or other interactive behaviors 
            // to the beam. This allows the beam to respond to user input, such as clicks or dragging, if applicable.
            AttachBeamEventHandlers(); // Attach mouse event handlers to the beam for user interaction.

            // Step 10: Add the beam and label to the Canvas.
            // The 'AddBeamToCanvas' function adds both the beam and its corresponding label to the canvas. 
            // This ensures that both the visual beam and its label are rendered and displayed on the user interface.
            AddBeamToCanvas(newBeam, beamLabel); // Add both the beam and its label to the canvas for rendering.

            // Step 11: Add beam-label mapping.
            // A mapping between the beam and its label is stored in the 'beamLabels' dictionary. This mapping allows for easy 
            // retrieval of the label associated with a specific beam if further operations need to be performed.
            beamLabels[newBeam] = beamLabel; // Store the mapping of the beam to its label.

            // Step 12: Insert beam data into a JSON file (optional).
            // If the 'insertToJson' flag is set to true, the method performs an asynchronous operation to save the beam's data 
            // (such as position and label text) into a JSON file. This can be useful for persistence or future retrieval of beam data.
            if (insertToJson)
            {
                InsertBeamDataIntoJsonFile(topPosition, leftPosition, beamLabel.Text); // Insert beam data into JSON asynchronously.
                
            }
        }

        /// <summary>
        /// This method is responsible for creating a rectangular beam, positioning it within a Canvas, 
        /// applying transformations such as width and height adjustments, and setting various visual properties. 
        /// It also adds the created beam to the Canvas for rendering in the user interface.
        /// The beam is represented as a rectangle and customized based on the provided parameters such as color, 
        /// position, width, and height. Additionally, the method ensures that the beam's visual attributes, 
        /// including its size and positioning, are configured appropriately before rendering it on the canvas.
        /// </summary>
        /// <param name="leftPosition">
        /// This parameter defines the horizontal positioning (X-coordinate) of the rectangular beam on the Canvas. 
        /// The 'leftPosition' determines where the top-left corner of the beam will be placed on the X-axis of the canvas. 
        /// It is a key factor in determining the beam's placement relative to other elements or the Canvas itself.
        /// </param>
        /// <param name="topPosition">
        /// This parameter specifies the vertical positioning (Y-coordinate) of the top-left corner of the rectangular beam on the Canvas. 
        /// It determines the vertical starting point of the beam relative to the top of the canvas. This positioning controls the beam's 
        /// location along the Y-axis.
        /// </param>
        /// <param name="width">
        /// The 'width' parameter sets the horizontal size (i.e., span) of the beam. It defines the extent of the beam along the X-axis.
        /// The width of the beam will be directly applied to the rectangle representing the beam, controlling its overall size horizontally.
        /// </param>
        /// <param name="height">
        /// This parameter sets the vertical size (i.e., span) of the beam. The 'height' defines how tall the beam is vertically along the Y-axis.
        /// The height value is used to adjust the size of the beam on the canvas, making it taller or shorter depending on the given input.
        /// </param>
        /// <param name="beamColor">
        /// The 'beamColor' parameter represents the brush (color) used to fill the beam (rectangle). It allows customization of the visual 
        /// appearance of the beam, enabling the selection of different colors. The 'beamColor' parameter is a 'Brush' type, which can be 
        /// used to apply various color styles or gradients to the beam.
        /// </param>
        /// <returns>
        /// A Task representing the asynchronous operation of creating and positioning the beam. Since the method is asynchronous, 
        /// it may perform operations such as setting up bindings or waiting for rendering processes to complete in the background.
        /// </returns>
        public static async Task CreateBeam(
           double leftPosition,
           double topPosition,
           double width,
           double height,
           System.Windows.Media.Brush beamColor)
        {
            // Step 1: Create a new beam (rectangle) by calling the helper method 'CreateBeam'.
            // The 'CreateBeam' function initializes a new beam (represented as a rectangle) with the specified beam color and 
            // a default value of 'false' for the deleteable status (indicating that the beam is not immediately deletable).
            // The color of the beam is set by the 'beamColor' parameter passed to this method.
            // 'Convert.ToBoolean(0)' is used to ensure that the beam is initialized as not deletable.
            newBeam = CreateBeam(Convert.ToBoolean(0), beamColor); // Initialize the beam (rectangle) with the specified color.

            // Step 2: Set the factor for the beam. This could be a scaling factor or another visual adjustment 
            // to influence the appearance or size of the beam in the canvas. The factor is set to 1, which likely means 
            // no scaling is applied by default. The 'RectangleHelpers.SetFactor' method is a helper function that adjusts the 
            // beam's appearance or behavior.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the factor (e.g., scale) of the beam to 1 (no scaling applied).

            // Step 3: Add the newly created beam to the 'newBeams' collection.
            // This collection (likely a list) is used to keep track of all the beams that have been created. 
            // Adding the new beam to this list ensures that it is managed and can be referenced or manipulated later if needed.
            newBeams.Add(newBeam); // Add the new beam to the global collection for management.

            // Step 4: Set the width of the beam using the 'SetBeamWidthBinding' method.
            // The 'SetBeamWidthBinding' method applies a multi-binding for setting the width of the beam, ensuring that the width is 
            // dynamically adjusted. The method might allow the beam's width to be bound to different data sources or allow further updates.
            SetBeamWidthBinding(newBeam, width, 1); // Set the width of the beam using the specified width and a factor of 1 (likely for no scaling).

            // Step 5: Set the horizontal position of the beam on the canvas.
            // This step uses 'Canvas.SetLeft' to set the 'leftPosition' of the beam, which places it on the X-axis of the canvas.
            // The position defines where the left side of the beam will appear within the canvas.
            Canvas.SetLeft(newBeam, leftPosition); // Position the beam horizontally on the canvas at the specified 'leftPosition'.

            // Step 6: Set the vertical position of the beam on the canvas.
            // The 'Canvas.SetTop' method is used to position the beam on the Y-axis of the canvas. The top-left corner of the beam 
            // will be placed at the specified 'topPosition' value.
            Canvas.SetTop(newBeam, topPosition); // Position the beam vertically on the canvas at the specified 'topPosition'.

            // Step 7: Set the width and height of the beam.
            // The width and height properties of the beam are directly set to the provided values. These determine the beam's overall 
            // size and visual representation on the canvas.
            newBeam.Width = width;   // Set the beam's width to the specified value.
            newBeam.Height = height; // Set the beam's height to the specified value.

            // Step 8: Add the beam to the Canvas for rendering.
            // After all properties (position, size, etc.) have been set, the beam is added to the canvas. 
            // This ensures that the beam is rendered visually on the screen, and any transformations or positioning 
            // are applied in the context of the canvas layout.
            _beamCanvas.Children.Add(newBeam); // Add the newly created beam to the canvas for rendering and display.
        }

        /// <summary>
        /// This method is used to create a rectangular beam and position it on a canvas at the specified coordinates, 
        /// apply transformations such as resizing, rotation, and set visual properties like color. The beam represents 
        /// a fundamental graphical element on the canvas, and this method allows for both the creation of the beam and 
        /// the application of transformations such as width, height, and rotation. The beam is rendered based on the provided 
        /// color, and transformations are applied relative to its center.
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the rectangular beam on the canvas. 
        /// This value determines where the beam will be positioned along the X-axis within the canvas container.
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the rectangular beam on the canvas.
        /// This value determines where the beam will be placed along the Y-axis, i.e., its vertical positioning 
        /// within the canvas container. It is the starting point of the beam on the Y-axis.
        /// </param>
        /// <param name="width">
        /// The width of the beam (i.e., its horizontal span) that defines the extent of the beam along the X-axis.
        /// The width controls how far the beam extends horizontally on the canvas. This value determines the 
        /// visual size of the beam in the horizontal direction.
        /// </param>
        /// <param name="height">
        /// The height of the beam (i.e., its vertical span) that defines the extent of the beam along the Y-axis.
        /// This value controls the visual size of the beam in the vertical direction, determining how tall the 
        /// beam appears on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The brush that defines the color of the beam. The color is applied to the fill of the rectangle 
        /// representing the beam. This allows for visual customization of the beam, which can be useful in 
        /// distinguishing different types of beams or visual elements in a design.
        /// </param>
        /// <param name="angle">
        /// The rotation angle applied to the beam. This parameter defines the angle in degrees by which the 
        /// beam will be rotated around its center. The rotation is relative to the beam's center and allows 
        /// for creating angled beams that are visually rotated on the canvas.
        /// </param>
        /// <returns>
        /// A Task representing the asynchronous operation of creating and transforming the beam. This allows 
        /// for asynchronous processing of the beam creation and rendering process.
        /// </returns>
        public static async Task CreateBeam(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor,
            double angle)
        {
            // Step 1: Create a new beam (Rectangle) using a helper function to generate the beam object.
            // The 'CreateBeam' function is assumed to initialize a new Rectangle object based on the provided color 
            // and other attributes. The beam is initially created with a default deleteable status (represented here as 'false' 
            // via 'Convert.ToBoolean(0)'). The 'beamColor' parameter is passed to set the color of the rectangle.
            newBeam = CreateBeam(Convert.ToBoolean(0), beamColor); // Create the beam using the provided beam color and deleteable status.

            // Step 2: Set the factor for the new beam, initializing it to a value of 1. The 'RectangleHelpers.SetFactor' method 
            // may adjust specific properties of the beam, such as scaling or visual styling.
            // The factor is applied to modify how the beam is rendered or behaves in the context of the layout.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the scale factor of the beam to 1 (no scaling).

            // Step 3: Add the newly created beam to a collection of beams, ensuring that it is tracked for future reference or manipulation.
            // 'newBeams' is a collection (likely a List or similar structure) that holds all beams in the scene.
            newBeams.Add(newBeam); // Add the beam to the global list of beams for management.

            // Step 4: Set the width of the beam using a method called 'SetBeamWidthBinding'.
            // The width is defined by the 'width' parameter, and the method allows for multi-binding, ensuring that the width 
            // dynamically updates when required. This could be beneficial in scenarios where the beam width needs to be adjusted 
            // based on certain conditions or inputs.
            SetBeamWidthBinding(newBeam, width, 1); // Set the width of the new beam using the specified width parameter.

            // Step 5: Position the beam on the canvas by setting its 'left' and 'top' position using Canvas.SetLeft and Canvas.SetTop.
            // This positions the beam at the specified 'leftPosition' and 'topPosition' coordinates, placing it within the canvas 
            // layout at the designated location.
            Canvas.SetLeft(newBeam, leftPosition);   // Position the beam on the canvas horizontally at 'leftPosition'.
            Canvas.SetTop(newBeam, topPosition);     // Position the beam on the canvas vertically at 'topPosition'.

            // Step 6: Set the width and height of the beam (rectangle).
            // The width and height values are directly applied to the 'newBeam' rectangle, defining the physical size of the beam 
            // on the canvas based on the provided 'width' and 'height' parameters.
            newBeam.Width = width;   // Set the width of the beam to the provided value.
            newBeam.Height = height; // Set the height of the beam to the provided value.

            // Step 7: Apply a rotation transformation to the beam.
            // This section creates a new 'RotateTransform' that applies the specified 'angle' to the beam. The rotation is centered 
            // around the beam's center (as specified by the render transform origin in the next step). The angle is expressed in 
            // degrees and determines how much the beam will be rotated.
            RotateTransform rotateTransform = new RotateTransform(angle); // Create a RotateTransform to rotate the beam by the specified angle.

            // Step 8: Set the render transformation to apply the rotation.
            // The rotation transformation is applied to the beam's render transform, ensuring that the rotation is applied 
            // visually to the rendered beam object in the UI.
            newBeam.RenderTransform = rotateTransform; // Apply the rotation transformation to the beam.

            // Step 9: Set the rotation origin to the center of the beam.
            // By setting the 'RenderTransformOrigin' property to (0.5, 0.5), the beam is rotated around its center 
            // rather than one of its corners. This ensures that the beam remains in place while being rotated, 
            // rather than rotating around a corner or edge.
            newBeam.RenderTransformOrigin = new System.Windows.Point(0.5, 0.5); // Set the rotation origin to the center of the beam.

            // Step 10: Add the beam to the Canvas for rendering.
            // After all transformations (positioning, scaling, and rotation) have been applied, the beam is added to the canvas 
            // for it to be rendered visually. The '_beamCanvas' is a reference to the container (Canvas) in which all the beams 
            // are placed for display.
            _beamCanvas.Children.Add(newBeam); // Add the newly created and transformed beam to the canvas for rendering.
        }

        /// <summary>
        /// This method creates a slanted polygon to represent a beam with a 45-degree angle, positions it on the canvas, and adds it to 
        /// the visual layout for the user to interact with. The polygon's geometry is calculated based on the provided width and height values, 
        /// while its position on the canvas is determined by the given left and top coordinates. The color of the polygon is customizable 
        /// through the 'beamColor' parameter, allowing different beam color schemes for different visual representations.
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will be placed along the X-axis within the canvas container. It defines the starting point of the beam on the horizontal axis.
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will be placed along the Y-axis, i.e., its height on the screen. It defines the starting point of the beam on the vertical axis.
        /// </param>
        /// <param name="width">
        /// The width (horizontal span) of the slanted polygon (beam). This value defines the distance from the top-left corner to the 
        /// top-right corner of the polygon along the X-axis. The width impacts how far the beam extends horizontally on the canvas.
        /// </param>
        /// <param name="height">
        /// The height (vertical span) of the slanted polygon (beam). This value defines the distance from the top edge to the bottom edge 
        /// of the polygon. It controls how "tall" the beam will be rendered on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The brush that will fill the interior of the polygon (beam). This color defines the visual appearance of the beam. It allows the 
        /// beam to be styled with different colors for different visual representations (such as red for certain types of beams, or green 
        /// for others).
        /// </param>
        public static async Task CreatePolygon45(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor)
        {
            // Create a new Polygon object that represents the slanted beam. The Polygon class allows us to define a multi-sided shape.
            // In this case, it's being used to create a four-sided polygon representing a slanted beam.
            Polygon newBeam = new Polygon
            {
                Fill = beamColor, // This sets the fill color of the polygon to the color defined by the 'beamColor' parameter.
                                  // The 'beamColor' is a brush, which can represent a solid color, gradient, or pattern.
                                  // This will visually style the interior of the polygon.

                // Define the points that make up the polygon. These points will create a quadrilateral shape that looks like a slanted beam.
                Points = new PointCollection
        {
            // The first point represents the top-left corner of the beam.
            // The beam starts from the top-left corner at (0, 0), which is the origin of the polygon.
            new System.Windows.Point(0, 0),           // Top-left corner of the beam.

            // The second point represents the top-right corner of the beam.
            // The X-coordinate is set to 'width', and the Y-coordinate is calculated as '32 * 0.5',
            // which gives the vertical displacement to create a slanted appearance.
            new System.Windows.Point(width, 32 * 0.5), // Top-right corner, with an angle created by adjusting the Y-coordinate.

            // The third point represents the bottom-right corner of the beam.
            // It is positioned at the far-right of the polygon (X-coordinate = 'width') and the full vertical span (Y-coordinate = 'height').
            new System.Windows.Point(width, height),  // Bottom-right corner, extending the beam vertically.

            // The fourth point represents the bottom-left corner of the polygon.
            // This point is aligned vertically with the top-left corner but extends to the full height of the beam, creating the base of the slanted shape.
            new System.Windows.Point(0, height)       // Bottom-left corner, with the same horizontal X-coordinate as the top-left.
        }
            };

            // Set the position of the polygon on the canvas.
            // Canvas.SetLeft positions the top-left corner of the polygon horizontally at the given 'leftPosition'.
            // Canvas.SetTop positions the top-left corner of the polygon vertically at the given 'topPosition'.
            Canvas.SetLeft(newBeam, leftPosition);   // Positions the polygon horizontally at the 'leftPosition' value.
            Canvas.SetTop(newBeam, topPosition);     // Positions the polygon vertically at the 'topPosition' value.

            // After positioning, we add the polygon to the canvas for it to be displayed visually.
            // The '_beamCanvas' refers to the canvas object in which all beam elements are placed and rendered.
            _beamCanvas.Children.Add(newBeam);      // Adds the newly created polygon (beam) to the canvas, making it part of the UI.
        }

        /// <summary>
        /// This method is responsible for creating a slanted polygon that represents a beam, positioning it on the canvas, and adding it to the 
        /// visual layout for the user to interact with. The polygon's geometry is calculated based on the provided width and height values, 
        /// while its position on the canvas is determined by the given left and top coordinates. The color of the polygon is set using 
        /// a brush, allowing the visual appearance of the beam to be customized. 
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will appear along the X-axis within the container (typically a <see cref="Canvas"/> element).
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will appear along the Y-axis within the container.
        /// </param>
        /// <param name="width">
        /// The horizontal span (width) of the slanted polygon (beam). This value defines the distance between the top-left corner and the 
        /// top-right corner of the beam, which impacts the overall appearance of the slanted beam. The larger the width, the more extended 
        /// the beam will be horizontally.
        /// </param>
        /// <param name="height">
        /// The vertical span (height) of the slanted polygon (beam). This value defines the distance between the top edge and bottom edge 
        /// of the beam. It determines how "tall" the beam will appear when rendered on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The color brush that fills the interior of the polygon (beam). This value determines the color of the beam, allowing it to be 
        /// customized based on the specific design needs. It could be any color or pattern defined in the <see cref="Brushes"/> class.
        /// </param>
        public static async Task CreatePolygon125(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor)
        {
            // Create a new Polygon object that represents the slanted beam. A Polygon is a shape that can have any number of sides and can 
            // be filled with a color or a gradient. In this case, it’s being used to visually represent a beam in the form of a slanted quadrilateral.
            Polygon newBeam = new Polygon
            {
                Fill = beamColor, // This sets the fill color of the polygon to the color defined by the 'beamColor' parameter.
                                  // The color is applied to the interior of the polygon, visually defining the beam's color in the UI.
                Points = new PointCollection
        {
            // Define the points that make up the polygon. The points are defined in clockwise order starting from the top-left corner.

            // The first point is the top-left corner of the beam, placed at the coordinates (0, 0).
            // This is where the beam starts from, representing the top left of the slanted polygon.
            new System.Windows.Point(0, 0),           // Top-left corner of the beam (origin of the polygon).
            
            // The second point is the top-right corner of the beam, placed at the specified 'width' on the X-axis,
            // and at 0 on the Y-axis, indicating it's still at the top edge but horizontally shifted by 'width'.
            new System.Windows.Point(width, 0),      // Top-right corner, aligned horizontally with the 'width' parameter.
            
            // The third point represents the bottom-right corner of the beam. It’s placed at the 'width' on the X-axis and 
            // the 'height' on the Y-axis, essentially extending the beam vertically to create a slanted shape.
            new System.Windows.Point(width, height), // Bottom-right corner, at 'width' horizontally and 'height' vertically.
            
            // The fourth point defines the bottom-left corner of the polygon, positioned at a certain offset from the left.
            // The '38 * 0.5' value moves the point slightly inward from the left edge, and it's aligned at the same vertical position 
            // as the bottom-right corner. This creates the slanted shape of the beam.
            new System.Windows.Point(38 * 0.5, height) // Bottom-left corner of the beam, slightly offset horizontally by 38 * 0.5.
        }
            };

            // Set the position of the polygon on the canvas. The Canvas.SetLeft and Canvas.SetTop methods position the top-left corner
            // of the polygon (the "origin" of the polygon) based on the given 'leftPosition' and 'topPosition' values.
            // This places the beam at the desired location on the canvas where it will be rendered.
            Canvas.SetLeft(newBeam, leftPosition);   // Positions the polygon horizontally at the specified 'leftPosition'.
            Canvas.SetTop(newBeam, topPosition);     // Positions the polygon vertically at the specified 'topPosition'.

            // After setting the position, we now add the newly created polygon (beam) to the canvas so it can be displayed visually.
            // The _beamCanvas is a reference to the canvas element where all the beams are placed. Adding the polygon to this collection
            // makes it part of the visual hierarchy, allowing it to be seen on the UI.
            _beamCanvas.Children.Add(newBeam);      // Adds the polygon to the canvas, rendering it on the screen at the specified position.

            // The method is defined as 'async', though no asynchronous operations are used here. In the future, this could be expanded
            // to handle longer-running tasks (such as loading or processing data asynchronously) while allowing the UI to remain responsive.
        }

        /// <summary>
        /// Creates a new beam asynchronously and sets up its properties, such as position, size, and binding.
        /// The beam is represented by a <see cref="Rectangle"/> and is assigned various event handlers.
        /// If a centerline is specified, a <see cref="Line"/> is also created and added to the beam.
        /// Additionally, a label is created for the beam and added to the canvas.
        /// </summary>
        /// <typeparam name="T">
        /// The type of the selected item that will be bound to the beam. This allows flexibility in the data associated with the beam.
        /// </typeparam>
        /// <param name="id">
        /// The ID of the new beam, which may be used for identification or storage purposes.
        /// </param>
        /// <param name="leftPosition">
        /// The X-coordinate (horizontal position) where the new beam will be placed on the canvas.
        /// </param>
        /// <param name="topPosition">
        /// The Y-coordinate (vertical position) where the new beam will be placed on the canvas.
        /// </param>
        /// <param name="width">
        /// The width of the new beam (rectangle) that is created. This determines how wide the beam will be.
        /// </param>
        /// <param name="height">
        /// The height of the new beam, indicating its vertical size.
        /// </param>
        /// <param name="factor">
        /// A scaling factor used to adjust certain beam properties, such as its width or other dependent values.
        /// </param>
        /// <param name="label">
        /// The label text to be displayed on the beam. If an empty string is passed, the label won't be shown.
        /// </param>
        /// <param name="deleteable">
        /// A flag indicating whether the beam is deleteable (represented as an integer, where 1 is deleteable and 0 is not).
        /// </param>
        /// <param name="beamColor">
        /// The color to be used for the fill of the beam, making the beam visually distinct.
        /// </param>
        /// <param name="selectedItem">
        /// The selected item that will be bound to the beam, providing dynamic data for the beam.
        /// </param>
        /// <param name="bindingItem">
        /// The property or item that the beam will be bound to in the context of the selected item.
        /// </param>
        /// <param name="centerline">
        /// A boolean flag that determines whether a centerline should be drawn for the beam.
        /// </param>
        /// <returns>
        /// An asynchronous task that represents the creation and configuration of the new beam.
        /// </returns>
        public static async Task CreateBeamAsync<T>(
            int id,
            double leftPosition,
            double topPosition,
            double width,
            double height,
            double factor,
            string label,
            int deleteable,
            System.Windows.Media.Brush beamColor,
            T selectedItem,
            string bindingItem,
            bool centerline = false) where T : new()
        {
            // Create a new beam (Rectangle) and set its properties
            newBeam = CreateBeam(Convert.ToBoolean(deleteable), beamColor);
            RectangleHelpers.SetFactor(newBeam, 1); // Set scaling factor for the beam
            newBeams.Add(newBeam); // Add the newly created beam to the list of beams

            // Set the width of the new beam using MultiBinding
            SetBeamWidthBinding(newBeam, width, factor);

            // Set the position of the new beam on the canvas
            Canvas.SetLeft(newBeam, leftPosition);
            Canvas.SetTop(newBeam, topPosition);

            // Set the size (width and height) of the new beam
            newBeam.Width = width;
            newBeam.Height = height;

            ///<summary>
            /// Beam Label Settings
            ///</summary>
            // Create and position the label for the new beam
            var labelYPosition = topPosition + 20; // Position the label below the beam by default
            labelYPosition = topPosition - 30; // Position the label slightly above the beam if not empty

            // If no label is provided, hide the label by positioning it off-screen
            if (label == "")
            {
                labelYPosition = -1000; // Move the label off the visible canvas area
            }

            // Create a TextBox to represent the label and bind it to the selected item
            TextBox beamTextBox = ObjectsHelper.CreateTextBox(selectedItem, bindingItem, labelXPosition, labelYPosition);

            // Attach a handler for the TextChanged event to the TextBox
            beamTextBox.TextChanged += (sender, e) =>
            {
                TextBoxChanged?.Invoke(sender, e); // Trigger event when the text changes
            };

            // Attach mouse event handlers to the new beam (Rectangle)
            AttachBeamEventHandlers();

            // Add the new beam and its label to the canvas
            AddBeamTextBoxToCanvas(newBeam, beamTextBox);

            // Add the beam-label mapping to track the label associated with this beam
            beamTextBoxs[newBeam] = beamTextBox;

            // Create the centerline for the beam if requested
            double X1 = leftPosition + width / 2; // Position the line at the center of the beam
            double Y1 = topPosition - 15; // Start the line slightly above the beam
            double X2 = leftPosition + width / 2; // The line's X2 is the same as X1, as it's a vertical line
            double Y2 = topPosition + height + 1; // End the line slightly below the beam

            // Create a Line object to represent the centerline of the beam
            Line centerLine = CreateLine(X1, Y1, X2, Y2, Convert.ToBoolean(deleteable));

            if (centerline) // If the centerline flag is set to true
            {
                // Add the centerline to the beam's visual representation (or canvas)
                AddCenterLineToBeam(centerLine);
            }
        }

        /// <summary>
        /// This is a helper function that is responsible for adding a <see cref="Line"/> element to the beam's visual representation on the canvas.
        /// The line in question is typically used to represent a central reference line that runs vertically through the beam.
        /// The primary purpose of this function is to visually indicate the middle or center of the beam for alignment or structural purposes.
        /// This can be especially useful when creating designs where the centerline helps in positioning, resizing, or visually inspecting the beam's symmetry.
        /// </summary>
        /// <param name="centerLine">
        /// The <see cref="Line"/> object that represents the centerline of the beam. This line is typically positioned vertically through the middle of the beam 
        /// and extends from the top to the bottom of the beam's dimensions. The <see cref="Line"/> is used here to help represent the structural or visual center 
        /// of the beam, which is helpful for both visual clarity and as a reference during editing or other CAD operations. This line will be added to the canvas 
        /// so that it becomes part of the display, allowing users to see and interact with it in the context of the rest of the beam's properties.
        /// </param>
        private static void AddCenterLineToBeam(Line centerLine)
        {
            // This method is called when a centerline is created for the beam, typically after the beam has been created and its size and position have been set.
            // The purpose of adding the centerline is to provide a clear visual reference of the beam's middle point, which is a common practice in structural design
            // and CAD applications to aid in alignment and measurements. By adding this line to the canvas, it ensures that the line is visually placed in the correct
            // location and rendered along with the beam itself.

            // The centerline is essentially a vertical line, often positioned based on the beam's horizontal width, and runs from the top of the beam to the bottom,
            // extending vertically across the beam. The line's placement is done dynamically, so it aligns with the beam's center, which is calculated when the beam
            // is created, and its width and position are set relative to the canvas or parent container. This process ensures that the centerline moves along with the beam
            // when the beam's position or size is modified.

            // Adding the centerline to the canvas is an important operation because the canvas is the visual container where all graphical elements (such as the beam
            // itself, labels, and other annotations) are displayed. By calling _beamCanvas.Children.Add(centerLine), the centerline becomes part of the visual hierarchy
            // of the canvas. This means that the line will be drawn, and it will be visible to users interacting with the canvas, making it easier to understand the
            // relative position and alignment of the beam and its associated elements.

            // The centerline's addition to the canvas also implies that any transformations, scaling, or movements of the beam will automatically affect the centerline as
            // well. The centerline will remain aligned with the beam’s center, even as the beam's position changes, making this a dynamic and responsive visual element
            // that provides real-time feedback about the beam's geometry. The line will be rendered according to the same coordinate system and scaling factors that apply
            // to the beam, ensuring consistency in how the beam and its centerline appear on the canvas.

            _beamCanvas.Children.Add(centerLine); // Add the centerline to the canvas to display it visually.
        }

        /// <summary>
        /// Sets properties and binding for the label associated with the beam.
        /// This method dynamically adjusts the label based on the beam's type and properties, such as its position and width.
        /// It also applies data binding to the label's text, so it updates automatically based on the beam's properties.
        /// The label's position is adjusted to appear above or below the beam, and its value is formatted according to the specified format.
        /// </summary>
        /// <param name="label">
        /// The label text to be used as a fallback value for the label if no binding value is available.
        /// This can be a description or identifier for the beam, and will be shown if binding fails.
        /// </param>
        /// <param name="beamLabel">
        /// The <see cref="TextBlock"/> representing the label that will be positioned and have its content set.
        /// The label's content will be dynamically bound to the beam's properties or fallback to the provided label string.
        /// </param>
        /// <param name="newBeam">
        /// The <see cref="Rectangle"/> representing the beam to which the label is associated.
        /// This beam's properties are used for setting the DataContext and determining the beam's position.
        /// </param>
        /// <param name="leftPosition">
        /// The X-coordinate (horizontal) position where the label will be placed relative to the beam.
        /// </param>
        /// <param name="topPosition">
        /// The Y-coordinate (vertical) position where the label will be placed relative to the beam.
        /// </param>
        /// <param name="width">
        /// The width of the beam, which might be used to calculate the label's value (e.g., if the label represents a length).
        /// </param>
        /// <param name="factor">
        /// A scaling factor used for calculating the fallback value when the label contains specific text, like "Potato".
        /// </param>
        private static void SetBeamLabelProperties(string label, TextBlock beamLabel, Rectangle newBeam, double leftPosition, double topPosition, double width, double factor)
        {
            // Dynamically determine which property to bind to based on beam type
            // The binding path is set to "Length" which could be a property of the beam (e.g., a length or size of the beam).
            string bindingPath = "Length";

            // Set the fallback value dynamically based on the binding path.
            // If the property value is unavailable, the fallback value will be used, which is the label string.
            string fallbackValue = label;

            // Create the binding object which binds the label's text property to the beam's length property.
            var binding = new Binding
            {
                // The Path specifies the property to bind to, here it's "Length".
                Path = new PropertyPath(bindingPath),

                // StringFormat is used to format the bound value. Here, it's formatted as a number with no decimal places.
                StringFormat = label + " {0:F0}",

                // FallbackValue is used when the binding value is not available, in which case it falls back to the label string.
                FallbackValue = fallbackValue
            };

            // Set Default Beam that having labels containing the word "Potato".
            // If the label contains "Potato", we calculate a new fallback value based on the width and factor.
            if (label.Contains("Potato"))
            {
                // For labels with "Potato", calculate the fallback value as the width of the beam divided by the factor.
                double value = Math.Floor(width / factor) / 1000;
                fallbackValue = (value % 1 == 0) ? value.ToString("F0") : value.ToString("F2");


                // Update the binding for the label to include the new fallback value, which will display a formatted string.
                binding = new Binding
                {
                    Path = new PropertyPath(bindingPath), // Using the same dynamic property path.
                    StringFormat = "50角 {0:F0} m", // Same string format for consistent display.
                    FallbackValue = string.Format("50角 {0:F0} m", fallbackValue) // Using the calculated fallback value.
                };

                label = string.Format("50角 {0:F0} m", fallbackValue);
            }



            // Set the beam as the DataContext for the label. This allows the label to inherit properties from the beam.
            // This could allow the label to dynamically reflect any changes made to the beam.
            beamLabel.DataContext = newBeam;

            // Apply the binding to the label's text property, making it update automatically when the beam's properties change.
            beamLabel.SetBinding(TextBlock.TextProperty, binding);

            // Set the X-coordinate (left) of the label, positioning it horizontally based on the leftPosition.
            // If labelXPosition is not defined elsewhere, this will set it to leftPosition.
            labelXPosition = leftPosition;
            Canvas.SetLeft(beamLabel, labelXPosition);

            // Set the Y-coordinate (top) of the label.
            // The label is positioned slightly below the beam (topPosition + 20) or above the beam (topPosition - 20).
            // The label's Y position could be adjusted based on the desired visual offset.
            //var labelYPosition = topPosition + 20; // Position the label below the beam.
            var labelYPosition = topPosition - 20; // Alternatively, position the label slightly above the beam.

            if(topPosition == 80 || topPosition == 230)
            {
                labelYPosition = topPosition + 20;
            }

            Canvas.SetTop(beamLabel, labelYPosition); // Set the label's position on the canvas.



        }

        /// <summary>
        /// Creates and returns a new <see cref="Rectangle"/> object representing a beam.
        /// The beam is assigned specific visual properties such as color, stroke, and cursor style.
        /// It also includes a custom flag (deleteable) that can be used to determine if the beam is eligible for deletion.
        /// </summary>
        /// <param name="deleteable">
        /// A boolean flag indicating whether the beam is deleteable. This flag is stored in the Tag property of the rectangle.
        /// </param>
        /// <param name="color">
        /// The fill color of the beam, which is used to determine the visual appearance of the beam.
        /// </param>
        /// <returns>
        /// A new <see cref="Rectangle"/> object that represents the beam, with specified properties.
        /// </returns>
        private static Rectangle CreateBeam(bool deleteable, System.Windows.Media.Brush color)
        {
            // Creates and returns a new Rectangle object representing the beam.
            return new Rectangle
            {
                // The Tag property is assigned the value of the deleteable flag.
                // The Tag property can store additional information about the rectangle (in this case, whether it is deleteable).
                // This could be useful later for deletion logic or identifying the beam for some other purpose.
                Tag = deleteable,

                // The Height property sets the vertical size of the rectangle (beam).
                // In this case, the beam's height is fixed at 20 pixels, which determines how tall the beam will be on the canvas.
                // This property controls the beam's visual height.
                Height = 20,

                // The Fill property sets the interior color of the rectangle (beam).
                // This color is determined by the 'color' parameter passed to the method.
                // The color can be customized for different beams to visually distinguish them.
                Fill = color,

                // The Stroke property sets the color of the outline (border) of the rectangle.
                // In this case, the border color is set to 'Pink', which visually outlines the beam.
                Stroke = System.Windows.Media.Brushes.Pink,

                // The Cursor property sets the cursor that appears when the user hovers over the rectangle.
                // In this case, the cursor is set to a 'Hand', which is typically used to indicate interactivity (like clicking).
                Cursor = System.Windows.Input.Cursors.Hand
            };
        }

        /// <summary>
        /// Creates and returns a new instance of a <see cref="Line"/> object with the specified starting and 
        /// ending coordinates, as well as other properties such as stroke style, thickness, and cursor type. 
        /// The method also accepts a parameter to determine whether the line is "deleteable," meaning it has a 
        /// specific tag attached to it that could be used for deletion or interaction in the future.
        ///
        /// This method is designed to create lines that can be added to a user interface, typically on a canvas 
        /// or similar container, where graphical elements such as lines need to be drawn dynamically. The parameters 
        /// provided allow the caller to specify where the line should be drawn (via the X1, Y1, X2, Y2 coordinates) 
        /// and whether it should be flagged as deleteable (via the deleteable boolean flag). The deleteable flag 
        /// could potentially be used later for managing the removal of the line or tracking lines that can be deleted 
        /// by the user through interactions.
        ///
        /// The specific properties of the line include:
        /// - **X1, Y1**: The starting coordinates (X1, Y1) of the line. These determine the position of the first 
        ///   endpoint of the line on the canvas.
        /// - **X2, Y2**: The ending coordinates (X2, Y2) of the line. These determine the position of the second 
        ///   endpoint of the line on the canvas.
        /// - **Tag**: The `Tag` property is set to the value of the `deleteable` parameter, which is a custom property 
        ///   that could be used later to determine if the line is deletable or should be flagged for removal. This could 
        ///   be useful in scenarios where lines are dynamically added and removed, such as in a drawing tool or 
        ///   graphic editor.
        /// - **StrokeDashArray**: The `StrokeDashArray` property is set to `{ 2, 2 }`, which makes the line appear 
        ///   dashed with a pattern of alternating 2-pixel segments and 2-pixel gaps. This gives the line a dashed style 
        ///   which can be helpful for visual distinction (e.g., to represent non-solid lines or paths).
        /// - **StrokeThickness**: The `StrokeThickness` property is set to `1`, determining the thickness of the 
        ///   line’s stroke. This controls how thick the line appears on the canvas. A value of 1 makes the line 
        ///   relatively thin, but it can be adjusted for thicker or thinner lines depending on the desired visual style.
        /// - **Stroke**: The `Stroke` property is set to `System.Windows.Media.Brushes.White`, which defines the color 
        ///   of the line. In this case, the line is white, making it visible on dark backgrounds or in contrast with 
        ///   other elements.
        /// - **Cursor**: The `Cursor` property is set to `System.Windows.Input.Cursors.Arrow`, meaning the default 
        ///   mouse cursor will be displayed when the user hovers over the line. This makes the interaction with the 
        ///   line feel standard, as it uses the typical arrow cursor for user interaction.
        /// 
        /// Overall, this method is a utility function that simplifies the process of creating and customizing lines 
        /// in the graphical user interface. By encapsulating these properties in a single function, the method helps 
        /// improve maintainability and readability of the code when lines are added to the canvas. The line created 
        /// by this method could be used in a variety of scenarios such as connecting objects, creating grid lines, 
        /// or drawing paths in an interactive graphical environment.
        ///
        /// <para>
        /// Example usage of this method:
        /// </para>
        /// <code>
        /// var line = CreateLine(50, 50, 150, 150, true);
        /// myCanvas.Children.Add(line); // Adds the line to a canvas
        /// </code>
        /// </summary>
        /// <param name="X1">The X-coordinate of the starting point of the line.</param>
        /// <param name="Y1">The Y-coordinate of the starting point of the line.</param>
        /// <param name="X2">The X-coordinate of the ending point of the line.</param>
        /// <param name="Y2">The Y-coordinate of the ending point of the line.</param>
        /// <param name="deleteable">A boolean indicating whether the line should be marked as deleteable.</param>
        /// <returns>A <see cref="Line"/> object with the specified properties.</returns>
        private static Line CreateLine(double X1, double Y1, double X2, double Y2, bool deleteable)
        {
            return new Line
            {
                // The Tag property is assigned the value of the deleteable flag.
                // This flag will allow you to later identify whether the line can be deleted.
                // It could be used for logic such as removing the line from the canvas or applying other delete-related behavior.
                Tag = deleteable,

                // The X1 property specifies the X-coordinate of the starting point of the line.
                // This determines where the line begins horizontally in the canvas or drawing area.
                // The value of X1 will be the starting horizontal position of the line.
                X1 = X1,

                // The Y1 property specifies the Y-coordinate of the starting point of the line.
                // This determines where the line begins vertically in the canvas or drawing area.
                // The value of Y1 will be the starting vertical position of the line.
                Y1 = Y1,

                // The X2 property specifies the X-coordinate of the ending point of the line.
                // This determines where the line will end horizontally, creating the line’s length and direction.
                // The value of X2 determines the horizontal distance from the starting point to the end of the line.
                X2 = X2,

                // The Y2 property specifies the Y-coordinate of the ending point of the line.
                // This determines where the line will end vertically, creating the line’s direction.
                // The value of Y2 determines the vertical distance from the starting point to the end of the line.
                Y2 = Y2,

                // The StrokeDashArray property defines the pattern of dashes and gaps used for the line.
                // In this case, the pattern is defined by the array { 2, 2 }, which means the line will have 2-pixel dashes followed by 2-pixel gaps.
                // This results in a dashed line that alternates between solid and empty segments, making the line look dotted or dashed.
                StrokeDashArray = new DoubleCollection { 2, 2 },

                // The StrokeThickness property defines the thickness of the line.
                // A value of 1 sets the line to a thin thickness, making the line appear slender.
                // This value can be adjusted to make the line thicker or thinner based on visual design preferences.
                StrokeThickness = 1,

                // The Stroke property sets the color of the line.
                // In this case, the color is set to white, which means the line will be displayed as a white color.
                // You can change this to any color you desire, such as red, green, blue, or even custom colors using RGB values.
                Stroke = System.Windows.Media.Brushes.White,

                // The Cursor property specifies what cursor icon will appear when the user hovers over the line.
                // In this case, the cursor is set to an arrow, which is the standard mouse pointer.
                // This can be changed to other cursor types, such as a hand or crosshair, to provide different visual feedback.
                Cursor = System.Windows.Input.Cursors.Arrow
            };
        }

        /// <summary>
        /// Calculates and returns the left position (horizontal position) of the beam on the canvas or within 
        /// its parent container. This method is designed to determine the appropriate left coordinate where a beam 
        /// should be positioned, but in its current implementation, it simply returns a constant value (0), which 
        /// indicates the beam is positioned at the far-left edge of the canvas or container.
        ///
        /// This method serves as a placeholder for future implementation where dynamic calculations will be 
        /// made to determine the beam's left position. As it stands, it doesn't yet take into account any factors 
        /// such as beam size, spacing, or other UI elements that might affect the positioning of the beam.
        ///
        /// In more complex versions of this method, you could expect to see calculations that consider:
        /// - The beam's width and the available space on the canvas or container to prevent overlap with other beams.
        /// - The current mouse position, to allow for dynamic positioning based on user interaction (e.g., drag and drop).
        /// - The presence of other UI elements or constraints that may affect the beam's placement, such as 
        ///   horizontal alignment within a grid or container.
        /// - Any layout properties or constraints (e.g., margins, padding, or predefined spacing rules) that the beam 
        ///   must adhere to in order to align with the overall UI layout and design system.
        ///
        /// At present, the method always returns 0, which effectively places the beam at the far left of the 
        /// container, regardless of any other factors. This is suitable for a simple initial layout or a starting 
        /// point where more sophisticated layout management can be added later.
        ///
        /// Potential enhancements or next steps for this method could include:
        /// - Dynamic calculations to determine the beam's exact left position based on its size and the size of 
        ///   other elements in the layout.
        /// - Incorporation of constraints or rules for positioning multiple beams without overlap, ensuring a 
        ///   logical and clear arrangement on the UI.
        /// - Integration with user interaction events (such as mouse movement or click events) to allow users to 
        ///   reposition beams interactively on the canvas.
        ///
        /// Overall, this method is designed as part of the system that controls beam placement, and while its 
        /// current implementation is simple, it will likely evolve to accommodate more complex scenarios as the 
        /// application grows and the requirements for beam positioning become more sophisticated.
        /// </summary>
        public static double CalculateBeamLeftPosition()
        {
            // Currently, the method returns a fixed value of 0, which places the beam at the far-left edge of the canvas.
            // In a more complete implementation, this value would be calculated based on various factors, such as beam size, 
            // available space, user input, or layout constraints.
            return 0;
        }

        /// <summary>
        /// Creates a new instance of a TextBlock to serve as a label for a beam, identified by its unique 'id'. 
        /// This method generates and returns a TextBlock with specific visual properties tailored for consistent 
        /// representation of beam labels within the graphical user interface (UI). The label's text is dynamically 
        /// generated based on the provided ID, formatted as "Beam {id}", where '{id}' is the unique identifier of 
        /// the beam. The label is designed to ensure it is clearly visible and properly aligned on the UI, using 
        /// a set of styling and alignment properties that are predefined to meet the design requirements of the UI.
        ///
        /// The method's flow involves creating a new TextBlock element, setting its `Text` property to a string 
        /// containing the beam's ID (formatted as "Beam {id}"), which ensures each beam in the UI has a distinct 
        /// and readable label. The label's appearance is customized by adjusting the following properties:
        /// 
        /// - `Foreground`: This is set to `Brushes.White` to ensure that the label's text stands out against 
        ///   the background, providing a high level of contrast and enhancing visibility. White text is commonly 
        ///   used for labels when the background is dark or colored, making it easier for users to read the label.
        /// - `FontSize`: The font size is set to 13, providing a good balance between readability and not occupying 
        ///   too much screen space. This size is optimal for typical UI designs where labels should be legible but 
        ///   not overwhelming.
        /// - `HorizontalAlignment`: The alignment is set to `HorizontalAlignment.Center`, meaning the label's text 
        ///   will be centered horizontally within the area available to it, ensuring a balanced, visually appealing 
        ///   presentation. This prevents the label from being too close to the left or right edge of the container.
        /// - `VerticalAlignment`: Similar to `HorizontalAlignment`, the vertical alignment is set to 
        ///   `VerticalAlignment.Center`, ensuring the text is placed in the center vertically within the container, 
        ///   making the label appear balanced relative to other UI elements.
        /// 
        /// This method is particularly useful for adding consistent labels to graphical representations of beams, 
        /// ensuring that each label follows the same styling conventions, providing a unified look across the UI. 
        /// The use of `TextBlock` ensures that the label is light in terms of resource usage, and the alignment 
        /// properties ensure that the label will be displayed in a way that doesn't interfere with other elements 
        /// on the UI. Once created, the returned TextBlock can be added to the canvas or other UI container that 
        /// represents the beam on the screen.
        ///
        /// In conclusion, this method simplifies the process of generating and displaying beam labels by providing 
        /// a single, reusable function that can be called whenever a new beam is added to the interface. By using 
        /// this method, you ensure that all beam labels are consistent, both in terms of appearance and alignment, 
        /// making it easier to maintain the UI and create an intuitive user experience.
        /// </summary>
        private static TextBlock CreateBeamLabel(long id)
        {
            return new TextBlock
            {
                // Set the label's text property to display the beam's unique identifier.
                // The text will be in the format "Beam {id}", where {id} is the unique identifier of the beam.
                // This ensures that each beam has a label that reflects its identity in the system.
                Text = $"Beam {id}",

                // Set the text color to white to ensure it stands out against most background colors.
                // White is a common choice for text on dark backgrounds because it offers high contrast and 
                // good visibility.
                Foreground = System.Windows.Media.Brushes.White,

                // Set the font size to 13 for readability. This size ensures that the text is legible without being 
                // too large, taking up excessive screen space. It's a balanced size suitable for most UI components.
                FontSize = 13,

                // Ensure that the label is centered horizontally within the available space in its container. 
                // This prevents the label from being aligned to the left or right edge of the container, making 
                // the UI appear more balanced and organized.
                HorizontalAlignment = HorizontalAlignment.Center,

                // Ensure that the label is centered vertically within its container. 
                // This keeps the label aligned properly within the context of other UI elements, 
                // enhancing the overall layout consistency.
                VerticalAlignment = VerticalAlignment.Center
            };
        }

        /// <summary>
        /// This method attaches several mouse event handlers to the 'newBeam' UI element (likely a graphical object 
        /// such as a Rectangle or Shape) to handle various user interactions. By connecting each event to a specific 
        /// method, it enables dynamic responses to mouse input, such as movement, clicks, and right-click actions. 
        /// The following events are attached:
        /// 
        /// - MouseMove: Triggered when the mouse moves over the 'newBeam' element. The corresponding handler 
        ///   (OnBeamMouseMove) is invoked to update the element's position or provide real-time visual feedback.
        /// 
        /// - MouseUp: Triggered when the mouse button is released over the 'newBeam'. The OnBeamMouseUp handler 
        ///   is called to finalize the action that was started with a mouse button press.
        /// 
        /// - MouseLeftButtonDown: Triggered when the left mouse button is pressed over the 'newBeam'. This event 
        ///   initiates actions like selecting the element or starting a drag operation, with the OnBeamMouseLeftButtonDown 
        ///   handler being invoked to handle the logic.
        /// 
        /// - MouseRightButtonDown: Triggered when the right mouse button is pressed over the 'newBeam'. The 
        ///   OnBeamMouseRightButtonDown handler opens a context menu or performs other actions specific to a right-click. 
        ///   A lambda expression is used to attach the handler for this event, enabling in-line method invocation.
        /// 
        /// This method facilitates the interactive functionality of the 'newBeam' element by binding mouse events 
        /// to their respective handlers. It is a crucial part of enabling an intuitive and responsive user interface 
        /// for interacting with graphical objects, allowing actions such as drag-and-drop, selection, and context menu 
        /// interactions to be executed smoothly. The method ensures that the application can respond dynamically to various 
        /// mouse gestures, providing a seamless user experience.
        /// </summary>
        public static void AttachBeamEventHandlers()
        {
            // Attaches event handlers to the 'newBeam' object (likely a UI element such as a Rectangle) 
            // to handle mouse-related events, enabling interactive behavior. 
            // Each line binds an event (such as mouse move, mouse up, etc.) to a specific handler 
            // (method) that responds when that event is triggered.

            // Attaches the MouseMove event to the OnBeamMouseMove event handler.
            newBeam.MouseMove += OnBeamMouseMove;

            // Attaches the MouseUp event to the OnBeamMouseUp event handler.
            newBeam.MouseUp += OnBeamMouseUp;

            // Attaches the MouseLeftButtonDown event to the OnBeamMouseLeftButtonDown event handler.
            newBeam.MouseLeftButtonDown += OnBeamMouseLeftButtonDown;

            // Attaches the MouseRightButtonDown event to the OnBeamMouseRightButtonDown event handler.
            // Here, a lambda expression is used to directly call the event handler.
            newBeam.MouseRightButtonDown += (sender, e) => OnBeamMouseRightButtonDown(sender, e);
        }

        // This is a public static event that allows subscribers to be notified when the mouse moves over the beam (a Rectangle).
        // The event handler is of type MouseEventHandler, which is a delegate type used for handling mouse-related events
        // that provide information about the mouse's position and related state.
        public static event System.Windows.Input.MouseEventHandler Beam_MouseMove;

        // This is a public static event triggered when the mouse button is released (MouseUp) over the beam (Rectangle).
        // The event handler is of type MouseButtonEventHandler, which is a delegate type specifically for handling mouse button events,
        // such as the release of the mouse button (MouseUp), which provides information on the button released and the event's timestamp.
        public static event MouseButtonEventHandler Beam_MouseUp;

        // This is a public static event that triggers when the left mouse button is pressed down on the beam (Rectangle).
        // The event handler is of type MouseButtonEventHandler, which handles the mouse button event for the left button (typically the primary button).
        // It is useful for detecting when the user interacts with the beam, typically used for initiating drag operations or selecting the beam.
        public static event MouseButtonEventHandler Beam_MouseLeftButtonDown;

        // This is a public static event triggered when the right mouse button is pressed down on the beam (Rectangle).
        // The event handler is of type EventHandler<BeamMouseButtonEventArgs>.
        // The use of a custom EventArgs type (BeamMouseButtonEventArgs) allows additional data, such as the mouse position, 
        // to be included with the event. This event is typically used to handle right-click interactions with the beam, 
        // such as showing a context menu or performing custom actions specific to right-clicking on the beam.
        public static event EventHandler<BeamMouseButtonEventArgs> Beam_MouseRightButtonDown;

        // This method is responsible for handling the MouseMove event for the beam (a Rectangle object) and invoking any registered handlers for the Beam_MouseMove event.
        // The method takes two parameters: 'sender' and 'e'.
        // - 'sender' is the object that triggered the event. In this case, it will be the beam (a Rectangle).
        // - 'e' is an instance of MouseEventArgs, which contains information about the mouse movement event, such as the position of the mouse on the screen, the mouse device, and any associated state.

        // The method first checks if there are any subscribers (event handlers) registered to the Beam_MouseMove event using the null conditional operator (?.).
        // If there are handlers registered, it will invoke the event by passing the 'sender' and 'e' parameters to the registered handlers.

        // The 'sender' is passed along so that the event handlers can identify which object triggered the event. 
        // The 'e' parameter contains the actual event data, such as the position of the mouse, which is crucial for any operation that tracks mouse movement,
        // such as updating the position of the beam, drawing lines, or showing visual effects on the beam based on mouse movement.

        // Here's a breakdown of the components:
        // - 'Beam_MouseMove' is the event that gets raised when the mouse moves over the beam (a Rectangle object).
        // - The '?.Invoke' operator ensures that the event is only triggered if there are subscribers to the event. 
        //    If there are no subscribers, the code does nothing, preventing a possible NullReferenceException.

        // This method is typically called from within the event handler that listens for the MouseMove event on the beam (Rectangle), 
        // forwarding the mouse event data to any other parts of the application that are interested in responding to the mouse movement.
        private static void OnBeamMouseMove(object sender, System.Windows.Input.MouseEventArgs e)
        {
            // This line is responsible for invoking the 'Beam_MouseMove' event, which is a custom event that 
            // has been designed to capture and respond to mouse movement specifically over a beam (typically represented 
            // by a Rectangle element) on the canvas. The mouse movement could signify various interactions with the beam, 
            // such as moving, dragging, resizing, or interacting with the beam in a CAD-style application. By raising this 
            // event, we enable the application to react dynamically to user actions. The event is raised when the user moves 
            // the mouse over the beam, allowing custom actions to be performed based on the movement of the cursor relative 
            // to the beam's position within the application interface.
            Beam_MouseMove?.Invoke(sender, e);
        }

        // This method handles the MouseUp event for the beam (a Rectangle).
        // It is called when the user releases the mouse button after dragging or interacting with the beam (Rectangle).
        // The method is designed to handle dragging behavior and visual feedback on the beam when the mouse button is released.
        private static void OnBeamMouseUp(object sender, MouseButtonEventArgs e)
        {
            // Check if dragging is in progress.
            // The `isDragging` flag is used to track whether the user is currently dragging the beam.
            // When the user releases the mouse button, we check this flag to handle the state of the dragging process.
            if (isDragging)
            {
                // If dragging is ongoing, set the flag to false to indicate that the drag operation has ended.
                // The flag is used to prevent any further dragging logic from being executed once the mouse button is released.
                isDragging = false;

                // Release the mouse capture that was previously set during the dragging operation.
                // When the mouse capture is active, the mouse input is directed to the element that has captured the mouse.
                // Calling `ReleaseMouseCapture` ensures that the mouse is no longer captured by the selected beam,
                // which allows the mouse events to be handled normally by other UI elements.
                selectedBeam.ReleaseMouseCapture();
            }

            // The sender represents the element that triggered this event. In this case, it's expected to be a Rectangle.
            // We cast the sender object to a Rectangle to allow access to its properties, specifically the Fill property.
            // The purpose of this block is to reset the visual feedback when the mouse button is released after dragging.
            Rectangle beam = sender as Rectangle;

            // Check if the sender object is a valid Rectangle.
            // If the sender is not a Rectangle (which should not happen in this context), the method simply returns.
            // This check helps ensure type safety and prevents errors related to invalid cast operations.
            if (beam != null)
            {
                // When the mouse button is released, change the fill color of the beam to a neutral color (gray).
                // This serves as a visual feedback mechanism, indicating that the beam is no longer being interacted with.
                // The color change provides a clear user experience signal that the drag operation has ended.
                beam.Fill = System.Windows.Media.Brushes.Gray; // Reset color feedback (Beam no longer being dragged)
            }

            // After handling the mouse release and updating the visual state of the beam,
            // we trigger the Beam_MouseUp event to notify any subscribers that the mouse button has been released.
            // This custom event allows other parts of the application to respond to the release of the mouse button,
            // such as updating data, UI elements, or initiating other actions based on the release of the beam.
            Beam_MouseUp?.Invoke(sender, e);
        }

        // This is the event handler method that is triggered when the user clicks the left mouse button down
        // on a beam (represented by a Rectangle element) within the canvas. The method is used to capture
        // the user's interaction with a specific beam, allowing for custom handling of left mouse button
        // press actions. 
        private static void OnBeamMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            // This line invokes the 'Beam_MouseLeftButtonDown' event. It triggers any methods or 
            // event handlers that are subscribed to the event. The event is designed to allow 
            // other parts of the application to react whenever a user interacts with a beam
            // using the left mouse button.

            // 'sender' represents the object that triggered the event. In this case, it is the beam 
            // (likely a Rectangle), which is the element that was clicked.
            // 'e' is the event argument that contains additional information about the mouse event, such as
            // the position of the mouse at the time of the click, which can be useful for handling
            // specific logic based on the mouse's location.

            Beam_MouseLeftButtonDown?.Invoke(sender, e);
        }

        // This method is called when the right mouse button is pressed down on a beam (Rectangle).
        // It handles the mouse right-click event, checks the validity of the selected beam, 
        // and gathers relevant information such as the mouse position and beam position to
        // trigger a custom event with this data. 
        private static void OnBeamMouseRightButtonDown(object sender, MouseButtonEventArgs e)
        {
            // Check if the sender is a Rectangle (a beam).
            // If the sender is not a Rectangle, exit early to avoid errors.
            // The "sender" is the object that triggered the event, which in this case is expected to be a Rectangle.
            if (sender is not Rectangle beam) return;  // If the sender is not a beam (Rectangle), stop the method.

            // Set the selected beam to the current beam (the one that was right-clicked).
            selectedBeam = beam;

            // Ensure the selected beam is valid. 
            // If the selected beam is null (which theoretically shouldn't happen as it's set above),
            // exit early to prevent further processing.
            if (selectedBeam == null) return;  // If there's no selected beam, stop the method.

            // Get the mouse position relative to the _beamCanvas (the canvas the beams are drawn on).
            // This helps to know where the user right-clicked within the canvas.
            Point mousePosition = e.GetPosition(_beamCanvas);

            // Gather the necessary information about the selected beam.
            // Get the top position of the selected beam relative to the _beamCanvas.
            topPosition = Canvas.GetTop(selectedBeam);  // Retrieves the top position of the beam on the canvas.

            // Calculate the left position of the selected beam. 
            // This might involve specific calculations based on the beam's layout or other parameters.
            leftPosition = CalculateBeamLeftPosition();  // This method calculates the left position of the beam.

            // Create custom event arguments for the MouseRightButtonDown event.
            // We create custom event args (BeamMouseButtonEventArgs) to include the mouse position
            // and any additional data we want to pass along with the event.
            var customEventArgs = new BeamMouseButtonEventArgs(e, mousePosition);

            // Trigger the Beam_MouseRightButtonDown event.
            // This custom event is invoked to notify any listeners (subscribers) that the right mouse button
            // was clicked on a beam, passing along the custom event args with mouse position information.
            Beam_MouseRightButtonDown?.Invoke(sender, customEventArgs);  // If there are subscribers, call the event.
        }

        // The BeamMouseButtonEventArgs class is an extension of MouseButtonEventArgs, a class in WPF used to represent
        // mouse button events like MouseDown, MouseUp, and others. By extending MouseButtonEventArgs, we can preserve all the
        // original event data while adding custom information—in this case, the MousePosition property. 
        // This allows us to track the exact location of the mouse when a mouse button event occurs, which might be important
        // for certain custom event handling scenarios such as drawing, drag-and-drop operations, or other UI interactions where
        // knowing the precise mouse position during an event is critical.
        public class BeamMouseButtonEventArgs : MouseButtonEventArgs
        {
            // The MousePosition property is a new piece of data that we're adding to the MouseButtonEventArgs class. 
            // This property allows us to store the position of the mouse on the screen at the moment when the mouse button event occurred.
            // MousePosition is of type Point, which is a structure representing a 2D point with X and Y coordinates.
            // This data will provide more detailed context for the mouse event than what is originally provided by MouseButtonEventArgs alone.
            public Point MousePosition { get; }

            // Constructor for BeamMouseButtonEventArgs takes two parameters:
            // 1. originalArgs (MouseButtonEventArgs): This represents the original event data that triggered the event. 
            // 2. mousePosition (Point): This is the custom data that we're adding to the event to track where the mouse was located during the event.
            // In the constructor, we pass the originalArgs to the base class constructor to initialize the inherited members, 
            // and then we store the mousePosition value in the MousePosition property.
            public BeamMouseButtonEventArgs(MouseButtonEventArgs originalArgs, Point mousePosition)
                // The base class constructor is called with the original mouse event data, specifically:
                // originalArgs.MouseDevice: The device (mouse) that triggered the event.
                // originalArgs.Timestamp: The timestamp of when the event occurred.
                // originalArgs.ChangedButton: The mouse button that was pressed or released during the event (e.g., Left, Right).
                // This ensures that the custom class inherits all of the original data from the base class, so the event is not missing any critical information.
                : base(originalArgs.MouseDevice, originalArgs.Timestamp, originalArgs.ChangedButton)
            {
                // Now, in addition to the data inherited from the base class, we assign the mousePosition 
                // that was passed to the constructor to the MousePosition property.
                // This will allow us to track the mouse's exact position when the event occurs.
                // In graphical applications or custom UI components, knowing the mouse position can be useful for tasks such as 
                // drawing shapes, detecting hover regions, dragging objects, etc.
                this.MousePosition = mousePosition;

                // The RoutedEvent is a property that represents the type of event that was raised. In WPF, events are routed
                // through the visual tree in a "bubbling" or "tunneling" manner. 
                // This is important because when an event is raised, it needs to be routed to the appropriate listeners or handlers
                // in the visual tree. By copying the RoutedEvent from the originalArgs, we are ensuring that the custom event
                // will be correctly routed according to the event's type, as if it were the original event.
                // This preserves the original behavior and routing mechanism of the event.
                RoutedEvent = originalArgs.RoutedEvent;

                // The Source property refers to the object that originally triggered the event. 
                // In the case of a mouse button event, this is typically the control or UI element
                // that the user clicked on (for example, a Button, a Canvas, a TextBox, etc.).
                // By copying the Source from the originalArgs, we preserve the context of the event—meaning the custom event
                // will behave exactly the same way as the original event in terms of its source.
                // This is crucial when working with event handlers, as they typically need to know which UI element generated the event.
                Source = originalArgs.Source;
            }
        }

        // Method to add a beam (Rectangle) and its corresponding label (TextBlock) to the _beamCanvas.
        // This method is responsible for adding both the visual representation of the beam (a Rectangle object)
        // and its associated label (a TextBlock that displays text, like the name or title of the beam) 
        // to the canvas so that they can be displayed in the user interface.
        private static void AddBeamToCanvas(Rectangle beam, TextBlock beamLabel)
        {
            // Adding the beam (a Rectangle) to the _beamCanvas
            // The beam is the visual representation of the object that the user can interact with.
            // By adding it to the _beamCanvas, it becomes part of the visual elements that are displayed to the user.
            // The beam will be rendered based on its properties (e.g., width, height, fill color, etc.).
            _beamCanvas.Children.Add(beam);

            // Adding the TextBlock (beamLabel) to the _beamCanvas.
            // The beamLabel is a TextBlock that serves as a label or description for the beam.
            // This can include identifying text, like the name of the beam, which helps the user understand what the beam represents.
            // By adding the TextBlock to the canvas, it will be displayed in the UI relative to the beam.
            _beamCanvas.Children.Add(beamLabel);
        }

        // Method to add a beam (Rectangle) and its corresponding TextBox (beamLabel) to the _beamCanvas.
        // This method works similarly to AddBeamToCanvas, except it adds a TextBox instead of a TextBlock.
        private static void AddBeamTextBoxToCanvas(Rectangle beam, TextBox beamLabel)
        {
            // Adding the beam (Rectangle) to the _beamCanvas.
            // Just like in AddBeamToCanvas, we first add the beam (a Rectangle) to the canvas so that it becomes part of the visual UI.
            // This step allows the user to see and interact with the beam within the canvas area.
            _beamCanvas.Children.Add(beam);

            // Adding the TextBox (beamLabel) to the _beamCanvas.
            // Unlike the TextBlock used in AddBeamToCanvas, this method adds a TextBox, which is an editable text field.
            // The TextBox allows the user to input or modify the text associated with the beam.
            // By adding the TextBox to the canvas, the user can interact with the text and change the label of the beam dynamically.
            _beamCanvas.Children.Add(beamLabel);
        }

        // The RemoveBeamFromCanvas method is a static method designed to remove a beam and its associated label 
        // from a canvas. In this case, the "beam" refers to a graphical element (likely a rectangle) that is displayed 
        // on a canvas, and the method will also remove a text label (represented by a TextBlock) that is associated with 
        // that beam, if it exists. This method is useful in scenarios where dynamic removal of graphical objects (such as beams) 
        // and their associated metadata (like labels) from a canvas is required. 
        public static void RemoveBeamFromCanvas(Rectangle beam)
        {
            // Try to find an associated label for the beam in the beamLabels dictionary.
            // The beamLabels dictionary maps a Rectangle (beam) to a TextBlock (label) that represents
            // the beam's text or description. The TryGetValue method attempts to retrieve the label 
            // associated with the given beam. If the beam has an associated label, it returns true and 
            // assigns the TextBlock to the "label" variable; otherwise, it returns false and does nothing.
            if (beamLabels.TryGetValue(beam, out TextBlock label))
            {
                // If a label exists for the beam, we remove the label from the canvas. 
                // _beamCanvas.Children is a collection of all child elements on the canvas, and 
                // the Remove method removes the label (a TextBlock) from this collection, thus removing it 
                // from the visual display of the canvas. 
                // Removing the label ensures that the beam's associated text is no longer visible when the beam is removed.
                _beamCanvas.Children.Remove(label);

                // After the label is removed from the canvas, we also remove it from the beamLabels dictionary.
                // The beamLabels dictionary maintains a mapping between beams and their corresponding labels. 
                // By removing the label from the dictionary, we ensure that no references to the label 
                // remain in memory, which helps avoid potential memory leaks or stale references.
                beamLabels.Remove(beam);
            }

            // After dealing with the label (if it exists), we now proceed to remove the beam itself from the canvas. 
            // The beam itself is represented by a Rectangle, and _beamCanvas.Children is again the collection 
            // of all child elements on the canvas. The Remove method removes the Rectangle (the beam) from this collection.
            // This will remove the visual representation of the beam from the canvas, effectively deleting it from the user interface.
            _beamCanvas.Children.Remove(beam);
        }

        // This method applies horizontal constraints to a beam's new position, ensuring it does not 
        // overlap with other beams and remains within the boundaries of the canvas. The method takes 
        // three parameters:
        // - newLeft: The intended new horizontal position (X-coordinate) of the beam.
        // - beamWidth: The width of the beam (Rectangle), which is used to determine boundaries.
        // - newTop: The vertical position (Y-coordinate) of the beam (used only for overlap checks).
        public static double ApplyHorizontalConstraints(double newLeft, double beamWidth, double newTop)
        {
            // Step 1: Check if the new beam position causes any horizontal overlap with existing beams.
            // The IsOverlappingHorizontally function checks whether the new horizontal position
            // causes the beam to overlap with other beams that are already placed on the canvas
            // at the same vertical position (same Y value). 
            if (IsOverlappingHorizontally(newLeft, beamWidth, newTop))
            {
                // If an overlap is detected, the method returns the current horizontal position 
                // of the selected beam (using Canvas.GetLeft(selectedBeam)), thus preventing the beam 
                // from being moved to the new position. This prevents collisions with other beams.
                return Canvas.GetLeft(selectedBeam); // Prevent movement if there's a collision.
            }

            // Step 2: Ensure that the beam stays within the left and right boundaries of the canvas.
            // This step prevents the beam from moving beyond the edges of the canvas. The boundaries 
            // are calculated to ensure the beam does not get pushed out of the visible area.

            // **Optional**: The following lines were commented out in the original code, but they provide
            // an alternative approach to determining the beam's boundaries.
            // Uncommenting the lines would enforce the beam not to go beyond the left or right edge 
            // of the canvas. The `newLeft` position is constrained to be at least 0 (left edge) and 
            // at most `beamCanvas.ActualWidth - beamWidth` (right edge).

            // newLeft = Math.Max(0, newLeft); // Prevent the beam from moving past the left edge.
            // double maxLeft = beamCanvas.ActualWidth - beamWidth; // Calculate the right boundary.

            // Step 3: Get the maximum possible left position for the beam. This can be determined based
            // on either the view model or a default value. The `GetMaxLeftBoundary` function is used
            // here to calculate the maximum allowed position of the beam, ensuring that it doesn't go 
            // beyond the right edge of the canvas (taking the width of the beam into account).
            double maxLeft = GetMaxLeftBoundary(beamWidth);

            // Step 4: Prevent the beam from moving past the leftmost edge of the canvas. The `Math.Max` 
            // function is used to ensure that the new horizontal position (newLeft) is not less than 0.
            // This ensures that the beam stays inside the left boundary of the canvas.
            newLeft = Math.Max(0, newLeft); // Prevent the beam from moving past the left edge.

            // Step 5: Apply the right boundary to prevent the beam from moving past the right edge of 
            // the canvas. The `Math.Min` function is used to ensure that the final value of newLeft 
            // is within the range [0, maxLeft], where `maxLeft` is the calculated right boundary. 
            return Math.Min(newLeft, maxLeft); // Apply the max boundary to prevent moving past the right edge.
        }

        // This method checks if the selected beam overlaps horizontally with any other beams 
        // on the canvas at the same vertical (Y) position. The overlap check only happens 
        // for beams that share the same Y coordinate (newTop). If any beam horizontally overlaps 
        // with the selected beam based on the new position, the method returns true, otherwise false.
        private static bool IsOverlappingHorizontally(double newLeft, double beamWidth, double newTop)
        {
            // Step 1: Iterate through all the beams currently placed on the canvas.
            // We use _beamCanvas.Children.OfType<Rectangle>() to get all the Rectangle objects (representing beams) 
            // from the canvas and iterate through each of them to check for potential overlap.
            foreach (var otherBeam in _beamCanvas.Children.OfType<Rectangle>())
            {
                // Step 2: Skip the comparison of the selected beam with itself.
                // Since we're checking for overlaps with other beams, we need to ensure that the 
                // selected beam is not being compared against itself. Therefore, we simply skip 
                // this iteration if the current `otherBeam` is the same as the `selectedBeam`.
                if (otherBeam != selectedBeam) // Don't check against itself
                {
                    // Step 3: Get the current position and size of the other beam.
                    // Here, we extract the left position, width, and top position of the `otherBeam` 
                    // (which is the beam we are checking for overlap against) to evaluate if there is 
                    // an overlap in the horizontal direction.

                    double otherLeft = Canvas.GetLeft(otherBeam);  // X position of the other beam
                    double otherWidth = otherBeam.Width;           // Width of the other beam
                    double otherTop = Canvas.GetTop(otherBeam);    // Y position of the other beam

                    // Step 4: Check if the selected beam overlaps horizontally with the other beam.
                    // The overlap logic focuses on comparing the X-axis positions of the two beams.
                    // We only check for overlap if both beams are at the same vertical position (newTop).
                    // The condition checks:
                    // - Whether the left edge of the selected beam (newLeft) is within the width of the other beam.
                    // - Whether the right edge of the selected beam (newLeft + beamWidth) crosses into the left side of the other beam.
                    // If either condition is true, it indicates that there is an overlap in the horizontal (X) direction.

                    // The condition is explained as:
                    // - `newTop == otherTop`: Ensure both beams are at the same vertical position (Y-coordinate).
                    // - `newLeft < otherLeft + otherWidth`: Ensure the left edge of the selected beam is to the left of the right edge of the other beam.
                    // - `newLeft + beamWidth > otherLeft`: Ensure the right edge of the selected beam is to the right of the left edge of the other beam.

                    if (newTop == otherTop && newLeft < otherLeft + otherWidth && newLeft + beamWidth > otherLeft)
                    {
                        // If the overlap condition is met, we immediately return true, indicating that 
                        // the selected beam overlaps with another beam horizontally.
                        return true; // There's an overlap in the X direction
                    }
                }
            }

            // Step 5: If no overlap was found after checking all beams, return false.
            // If none of the beams overlap with the selected beam, the method returns false 
            // to indicate that the selected beam does not cause any overlap horizontally.
            return false; // No overlap
        }

        // This method calculates the maximum possible horizontal position (left boundary) 
        // where a beam can be placed on the canvas. It takes into account the width of 
        // the beam and ensures that the beam will not move beyond a certain right edge of the canvas.
        // This function assumes a fixed right canvas boundary of 600 pixels (this can be adjusted if needed).
        private static double GetMaxLeftBoundary(double beamWidth)
        {
            // Step 1: Calculate the maximum left position based on the beam's width.
            // The maximum position on the left is the canvas width (600 pixels) minus the width of the beam.
            // This calculation ensures that the beam will not be placed so far to the right that it extends
            // beyond the right edge of the canvas.
            var maxLeft = 600 - beamWidth; // The rightmost position where the beam's left edge can be positioned

            // Step 2: Return the calculated maximum left boundary.
            // The result of this calculation is returned, which is the maximum horizontal position where
            // the beam can be placed. This ensures that the beam stays within the bounds of the canvas.
            return maxLeft;
        }

        // This method is responsible for cleaning up and removing specific UI elements 
        // from the canvas. It is used to remove buttons, combo boxes, or any other 
        // UI elements that are no longer required in the user interface.
        public static async Task RemoveItems(Button deleteButton, Button addButton, ComboBox lengthComboBox)
        {
            // Step 1: Remove the Delete Button from the canvas.
            // The RemoveUIElement method is called to handle the removal of the Delete Button.
            // This ensures that the Delete Button is removed from the canvas without any issues.
            await RemoveUIElement(deleteButton);
            await Dispatcher.Yield(DispatcherPriority.Background);
            // Step 2: Remove the Add Button from the canvas.
            // Similarly, the Add Button is also removed from the canvas using the RemoveUIElement method.
            await RemoveUIElement(addButton);
            await Dispatcher.Yield(DispatcherPriority.Background);
            // Step 3: Remove the Length ComboBox from the canvas.
            // The Length ComboBox is removed from the canvas just like the buttons above.
            await RemoveUIElement(lengthComboBox);

            await Dispatcher.Yield(DispatcherPriority.Background);
        }

        // This method handles the removal of a UI element (such as a button, combo box, etc.) 
        // from the canvas. It ensures that only valid elements that are already present in the canvas
        // will be removed to avoid any errors or exceptions.
        private static async Task RemoveUIElement(UIElement element)
        {
            // Step 1: Check if the element is not null and if it exists on the canvas.
            // This condition ensures that we are not attempting to remove a null or non-existing element,
            // which would lead to an exception.
            if (element != null && _beamCanvas.Children.Contains(element))
            {
                // Step 2: Remove the UI element from the canvas.
                // If the element is valid (not null) and is present on the canvas, we remove it from the _beamCanvas' Children collection.
                _beamCanvas.Children.Remove(element);
            }
        }

        // Helper method to extract the ID from the beam name.
        // This method assumes that the beam name follows a specific format where the ID is located
        // after the last underscore ('_') in the name. It attempts to parse the part after the 
        // last underscore as an integer, returning it as the ID if successful, or a default/error 
        // value if parsing fails.
        public static int GetBeamIdFromName(string name)
        {
            // Step 1: Check if the name contains an underscore ('_')
            // This is important because the method expects the name to have a specific format.
            // If there is no underscore, we assume that the name doesn't follow the expected structure.
            //if (name.Contains('_'))
            //{
            //    // Step 2: Split the name by the underscore character and get the last part
            //    // The Split method divides the name into an array based on the underscore separator.
            //    // We use Last() to get the part that comes after the last underscore.
            //    string numericPart = name.Split('_').Last(); // Get the part after the last underscore

            //    // Step 3: Try to parse the numeric part as an integer
            //    // The numeric part is expected to represent an integer, which will be the ID.
            //    // The TryParse method is used to safely attempt parsing without throwing exceptions.
            //    if (int.TryParse(numericPart, out int id))
            //    {
            //        // Step 4: Return the parsed ID if the parsing was successful
            //        return id; // Successfully parsed the numeric part as an integer
            //    }
            //    else
            //    {
            //        // Step 5: Handle the case where the numeric part is not a valid integer
            //        // If parsing fails, we can handle it by returning a default error value (-1 in this case).
            //        // Alternatively, an exception could be thrown if it's necessary to enforce strict validation.
            //        return -1; // Default or error value indicating parsing failure
            //    }
            //}
            //else
            //{
            //    // Step 6: Handle the case where the name doesn't contain an underscore
            //    // If the name doesn't follow the expected format (no underscore), return a default value.
            //    // This allows us to gracefully handle names that don't conform to the expected structure.
            //    return -1; // Default or error value indicating the absence of the underscore
            //}
            if (string.IsNullOrEmpty(name) || !name.Contains('_'))
                return -1;

            var parts = name.Split('_');
            return int.TryParse(parts[^1], out int id) ? id : -1;
        }

        // Updates the position of a beam's label to ensure it stays centered relative to the beam.
        // This method assumes that there is a collection of beam labels, and it moves the associated
        // label based on the left position of the beam and its width.
        public static async Task UpdateBeamLabelPosition(Rectangle beam, double beamLeft)
        {
            // Step 1: Try to retrieve the label associated with the beam from the beamLabels dictionary
            // The beamLabels dictionary stores the relationship between beams (Rectangle objects) and their
            // corresponding labels (TextBlock objects). We use TryGetValue to safely attempt to retrieve the label
            // without throwing an exception if the beam doesn't have a corresponding label.
            if (beamLabels.TryGetValue(beam, out TextBlock label))
            {
                // Step 2: Calculate the new position for the label to center it relative to the beam
                // The label's position needs to be adjusted so that it is horizontally centered above or below the beam.
                // The beam's left position (`beamLeft`) is the starting point.
                // To center the label, we calculate the horizontal offset as the difference between the beam's width
                // and the label's width, divided by 2. This gives us the necessary horizontal offset to center the label.
                // We then add this offset to the beam's left position to get the new position for the label.
                Canvas.SetLeft(label, beamLeft + (beam.Width - label.ActualWidth) / 2); // Center the label
            }
        }

        // Helper method to calculate the new left position based on mouse movement
        public static double CalculateNewLeftPosition(Point currentPosition)
        {
            // Calculate the new left position of the beam based on the current mouse position
            // and the previously recorded mouse offset. This ensures smooth and accurate movement
            // of the beam when the user drags it across the canvas.
            return currentPosition.X - BeamHelper.mouseOffset.X;
        }

        // Helper method to update the beam's position on the canvas
        public static async Task UpdateBeamPositionOnCanvas(double newLeft, double newTop)
        {
            // Set the new position of the beam on the canvas using the provided left and top values.
            // This updates the beam's location based on the new calculated position from the mouse movement.
            Canvas.SetLeft(BeamHelper.selectedBeam, newLeft);
            Canvas.SetTop(BeamHelper.selectedBeam, newTop);
        }

        public static double GetSafeLeft(UIElement element)
        {
            double left = Canvas.GetLeft(element);
            return double.IsNaN(left) ? 0 : left;
        }

        public static double GetSafeRight(UIElement element)
        {
            double right = Canvas.GetRight(element);
            return double.IsNaN(right) ? 0 : right;
        }

        public static Task AnimateCanvasLeftAsync(UIElement target, double to, double durationSeconds)
        {
            var tcs = new TaskCompletionSource<bool>();

            var animation = new DoubleAnimation
            {
                To = to,
                Duration = TimeSpan.FromSeconds(durationSeconds),
                EasingFunction = new CubicEase { EasingMode = EasingMode.EaseInOut }
            };

            animation.Completed += (s, e) => tcs.SetResult(true);

            Storyboard.SetTarget(animation, target);
            Storyboard.SetTargetProperty(animation, new PropertyPath("(Canvas.Left)"));

            var storyboard = new Storyboard();
            storyboard.Children.Add(animation);
            storyboard.Begin();

            return tcs.Task;
        }

    }

    public class GroupIdLengthSelectorConverter : IMultiValueConverter
    {
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            if (values.Length < 2) return Binding.DoNothing;

            string groupId = values[0].ToString();
            double lengthMin = values[1] as double? ?? 0;
            double lengthMax = values[2] as double? ?? 0;

            double selected = groupId == AppDbConfig.MaxBeamId ? lengthMin : lengthMax;

            if (parameter is string divisorString && double.TryParse(divisorString, out double divisor) && divisor != 0)
            {
                double result = selected / divisor;
                bool hasNoRemainder = selected % divisor < 0.001;
                return result.ToString(hasNoRemainder ? "F0" : "F2");
            }

            return selected.ToString("F0");
        }

        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture) =>
            throw new NotImplementedException();
    }

    public class GroupIdLengthSelectorConverterVisibility : IMultiValueConverter
    {
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            if (values.Length < 3) return Binding.DoNothing;

            string groupId = values[0]?.ToString();
            double lengthMin = values[1] as double? ?? 0;
            double lengthMax = values[2] as double? ?? 0;

            if (groupId == AppDbConfig.MaxBeamId)
            {
                // Hide if LengthMin is selected
                return string.Empty;
            }

            double selected = lengthMax;

            if (parameter is string divisorString && double.TryParse(divisorString, out double divisor) && divisor != 0)
            {
                double result = selected / divisor;
                bool hasNoRemainder = selected % divisor < 0.001;
                return result.ToString(hasNoRemainder ? "F0" : "F2") + " m";
            }

            return selected.ToString("F0") + " m";
        }

        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture) =>
            throw new NotImplementedException();
    }



    public class BeamUpdateEventArgs : RoutedEventArgs
    {
        public object SourceControl { get; }

        public BeamUpdateEventArgs(RoutedEvent routedEvent, object sourceControl)
            : base(routedEvent)
        {
            SourceControl = sourceControl;
        }
    }

    /// <summary>
    /// The <see cref="ObjectsHelper"/> class provides a collection of utility methods for working with various object types.
    /// It contains static methods designed to simplify and streamline common tasks related to objects, such as null checks, 
    /// type conversions, and cloning operations. This helper class is primarily intended for internal use within the application 
    /// to reduce boilerplate code and provide a more consistent and reusable approach to common object manipulations.
    ///
    /// Some of the core functionalities offered by this class include:
    /// <list type="bullet">
    ///     <item>
    ///         <description>Null Checks: Methods for checking whether objects are null or empty. These checks help prevent null reference exceptions 
    ///         and simplify the logic when working with optional or nullable objects.</description>
    ///     </item>
    ///     <item>
    ///         <description>Type Conversion: Methods for safely converting objects from one type to another. This functionality is useful for 
    ///         scenarios where dynamic data types are involved, or when dealing with serialization/deserialization.</description>
    ///     </item>
    ///     <item>
    ///         <description>Cloning: Methods that support deep and shallow cloning of objects. This is particularly useful when needing to create 
    ///         independent copies of objects without affecting the original instance.</description>
    ///     </item>
    ///     <item>
    ///         <description>Equality Comparisons: Methods that help in comparing two objects for equality, with support for custom comparison logic.
    ///         This can be useful for implementing scenarios where objects need to be compared by specific properties or criteria.</description>
    ///     </item>
    ///     <item>
    ///         <description>Object Initialization: Methods to simplify the initialization of objects with default values, including handling null 
    ///         values in complex object structures.</description>
    ///     </item>
    /// </list>
    /// 
    /// The <see cref="ObjectsHelper"/> class is designed to be flexible and extensible, allowing for the addition of more utility methods 
    /// as the need arises. It aims to minimize redundant code and improve the readability and maintainability of the application, 
    /// promoting better code practices and reducing the likelihood of errors.
    /// 
    /// Some use cases for the methods in this class might include:
    /// <list type="bullet">
    ///     <item>
    ///         <description>Performing null checks before invoking methods on objects to prevent exceptions in high-performance scenarios 
    ///         where null values are common.</description>
    ///     </item>
    ///     <item>
    ///         <description>Safely converting between different data types, such as converting string representations of data into more 
    ///         specific types (e.g., parsing strings into integers or decimals).</description>
    ///     </item>
    ///     <item>
    ///         <description>Cloning complex objects (e.g., when creating temporary copies of data models for processing) while ensuring 
    ///         that the original data remains intact.</description>
    ///     </item>
    ///     <item>
    ///         <description>Writing custom equality logic that compares objects based on certain properties or criteria rather than by 
    ///         reference or default equality comparisons.</description>
    ///     </item>
    ///     <item>
    ///         <description>Initializing complex objects with default values in a more declarative and readable manner.</description>
    ///     </item>
    /// </list>
    /// 
    /// The class can be extended to include additional object-related utility methods as the application grows, providing a central 
    /// location for object manipulation logic.
    /// 
    /// <remarks>
    ///     The methods in the <see cref="ObjectsHelper"/> class do not perform any thread synchronization, so they are primarily intended 
    ///     for use in single-threaded scenarios, or in multi-threaded environments where objects are not shared between threads.
    /// </remarks>
    public static class ObjectsHelper
    {
        /// <summary>
        /// Configures the properties and settings of a dynamic table control, allowing for customization of row height, visibility of buttons,
        /// and header visibility. This method is particularly useful when you need to modify the behavior and appearance of a table control
        /// based on different conditions such as whether specific buttons should be displayed or headers should be hidden.
        /// 
        /// The method adjusts various elements of the table control, such as setting the row height, hiding specific buttons, and configuring 
        /// the visibility of headers depending on the type of table control (e.g., `tableControl2`, `tableControl3`).
        /// 
        /// Key Components:
        /// 1. **Row Height**: The `RowHeight` parameter allows customization of the height for each row in the table, giving you control
        ///    over the vertical spacing of the table rows.
        /// 2. **Delete Button Visibility**: The `NeedDeleteButton` parameter controls the visibility of a delete button within the table.
        ///    If set to `true`, the delete button is shown; if `false`, it is hidden.
        /// 3. **Table Control Variants**: The `isTableControl2` and `isTableControl3` parameters allow you to modify the header visibility
        ///    for different types of table controls, controlling whether the headers should be visible in `DataGrid` or `DataGrid3`.
        /// 4. **Set Columns**: The `columns` parameter represents the list of columns to be applied to the table control, allowing you to
        ///    dynamically define the table's structure by specifying which columns should be shown and their properties.
        ///
        /// This method allows for easy and flexible configuration of table controls in a WPF application, helping to adjust the table's
        /// appearance and functionality based on the application's requirements.
        /// </summary>
        /// <param name="tableControl">The dynamic table control to be configured. This could be any table-like control, such as a DataGrid.</param>
        /// <param name="columns">The list of columns to be applied to the table control. Each column defines the structure of the data grid's display.</param>
        /// <param name="RowHeight">The height of each row in the table control. This affects the vertical spacing between rows.</param>
        /// <param name="NeedDeleteButton">A flag that determines whether the delete button should be shown in the table control.</param>
        /// <param name="isTableControl2">A flag that indicates whether the table control is of type 2, in which case the headers are hidden.</param>
        /// <param name="isTableControl3">A flag that indicates whether the table control is of type 3, in which case the headers are hidden.</param>
        public static void ConfigureTableControl(dynamic tableControl, List<DataGridColumn> columns, double RowHeight, bool NeedDeleteButton, bool isTableControl2, bool isTableControl3)
        {
            // Set the height of each row in the table control based on the provided RowHeight parameter
            tableControl.RowHeight = RowHeight; // The height of each row in the table

            // Set whether the delete button should be shown or hidden based on the NeedDeleteButton flag
            tableControl.NeedDeleteButton = NeedDeleteButton; // Hide or show the delete button

            // Hide the "Apply" button within the table control by setting its visibility to Collapsed
            tableControl.ApplyButton.Visibility = Visibility.Collapsed; // Hide the apply button

            // Hide the "Cancel" button within the table control by setting its visibility to Collapsed
            tableControl.CancelButton.Visibility = Visibility.Collapsed; // Hide the cancel button

            // Check the type of table control (isTableControl2 or isTableControl3) to determine which DataGrid to modify
            // Based on the flags isTableControl2 and isTableControl3, we modify the visibility of headers in the corresponding DataGrid

            if (isTableControl2)
            {
                // If this is TableControl2, hide the headers in the DataGrid
                tableControl.DataGrid.HeadersVisibility = DataGridHeadersVisibility.None;
            }
            else if (isTableControl3)
            {
                // If this is TableControl3, hide the headers in DataGrid3
                tableControl.DataGrid3.HeadersVisibility = DataGridHeadersVisibility.None;
            }
            else
            {
                // Default behavior: Hide the headers in the main DataGrid
                tableControl.DataGrid.HeadersVisibility = DataGridHeadersVisibility.None;
            }

            // Set the columns for the table control using the provided columns list.
            // This applies the column structure to the table control, defining which columns are shown and their properties
            tableControl.SetColumns(columns);
        }
        /// <summary>
        /// Creates and returns a <see cref="DataGridTemplateColumn"/> for displaying images in a WPF DataGrid.
        /// This method is used to generate a column that displays an image based on the data bound to the column's
        /// data source. The column is designed to use a template to render images dynamically at runtime. The binding path
        /// provided is used to bind the image data to the image element, and the column's width can be customized.
        /// 
        /// This method is typically used in scenarios where you need to display images (e.g., icons or thumbnails) in a
        /// DataGrid, allowing for dynamic data binding to visual elements in a WPF application.
        /// 
        /// Key components:
        /// 1. **Binding Path**: The `bindingPath` is a string that represents the property in the data source that will be bound to
        ///    the image element in the column. This is typically a property that holds an image URL, base64 string, or a byte array
        ///    representing the image data.
        /// 2. **Column Width**: The `width` parameter specifies the width of the image column. This can be adjusted as necessary to
        ///    control how much space the column takes up in the DataGrid.
        /// 3. **Cell Template**: The `CellTemplate` is a `DataTemplate` that defines how the content of each cell in the column is
        ///    displayed. In this case, it uses a `CreateImageVisualTree` method to generate an `Image` control that will display
        ///    the image bound to the `bindingPath`.
        /// 
        /// This method enables flexibility in displaying images within the DataGrid and allows for easy customization of the
        /// column's appearance and behavior. It leverages the powerful templating system of WPF to provide rich UI
        /// functionality within the DataGrid control.
        /// </summary>
        /// <param name="bindingPath">The binding path that specifies the property in the data source to bind the image data to.</param>
        /// <param name="width">The width of the image column (in pixels), allowing customization of the column's size.</param>
        /// <returns>A new instance of <see cref="DataGridTemplateColumn"/> configured to display images from the specified binding path.</returns>
        public static DataGridTemplateColumn CreateImageColumn(string bindingPath, double width)
        {
            // Creating a new DataGridTemplateColumn object
            return new DataGridTemplateColumn
            {
                // Setting the header of the column to the binding path
                // This could be a property name like "SuiheiEikaku" or something descriptive related to the image data
                Header = bindingPath,  // The name of the column (for example: "SuiheiEikaku")

                // Setting the width of the column based on the provided width parameter
                // This allows for flexible column sizing depending on the required image size
                Width = width,         // The width of the column (90 pixels)

                // Defining the cell template for how each cell in this column will display its content
                // The VisualTree property of the DataTemplate defines the structure and layout of the cell
                // Here, the CreateImageVisualTree method is used to create the visual representation for each cell
                CellTemplate = new DataTemplate
                {
                    // Creating the visual tree for each cell in this column
                    // The bindingPath is passed into the method to create an Image control bound to the data
                    VisualTree = CreateImageVisualTree(bindingPath)  // This creates an image from the given name
                }
            };
        }
        /// <summary>
        /// Creates a `FrameworkElementFactory` for a `TextBox` that is bound to a specified property for editing.
        /// This method generates a `TextBox` control and sets up data binding, enabling two-way binding with a specified
        /// source property to allow both reading and writing of data. The `TextBox` is typically used in data templates
        /// where user input needs to be captured and immediately reflected in the bound property.
        /// 
        /// This method allows for the dynamic creation of editable `TextBox` controls that are tightly coupled with the 
        /// data model, ensuring that changes made in the UI are automatically propagated back to the data source and vice versa.
        /// 
        /// Key Components:
        /// 1. **TextBox Creation**: The method uses `FrameworkElementFactory` to create a new instance of `TextBox`, which is
        ///    a common WPF control for editing textual data.
        /// 2. **Binding**: The `TextBox.Text` property is bound to a specified source property using `Binding`. The binding mode
        ///    is set to `TwoWay`, which ensures that any changes made to the `TextBox` will update the source property, and vice versa.
        /// 3. **Two-Way Binding**: The `BindingMode.TwoWay` ensures that changes in the `TextBox` are immediately reflected in
        ///    the data source and that the data source updates the `TextBox` when its value changes. This is crucial for scenarios
        ///    where user input needs to be immediately reflected in the data model (e.g., in editable columns of a `DataGrid`).
        /// 
        /// Use Case:
        /// This method is useful in scenarios where you need to create a `TextBox` that is part of a custom data template
        /// or when dynamically creating controls with data binding, such as for editing fields in a `DataGrid` or other data-bound controls.
        /// </summary>
        /// <param name="bind">The binding path for the `TextBox.Text` property. This string should correspond to a property on the data source.</param>
        /// <returns>A `FrameworkElementFactory` for creating a `TextBox` that is bound to the specified property for editing.</returns>
        public static FrameworkElementFactory CreateTextBoxEditingTemplate(string bind)
        {
            // Create a new FrameworkElementFactory for a TextBox. This will represent the TextBox element in the visual tree.
            var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));

            // Set up data binding for the TextBox.Text property. The Text property will be bound to the provided 'bind' path.
            // The BindingMode is set to TwoWay to ensure that changes in the TextBox are reflected in the data source and vice versa.
            textBoxFactory.SetBinding(TextBox.TextProperty, new Binding(bind) { Mode = BindingMode.TwoWay });

            // Return the created FrameworkElementFactory that can be used to build the TextBox control in a template.
            return textBoxFactory;
        }
        public static FrameworkElementFactory CreateImageVisualTree(string target)
        {
            var imageFactory = new FrameworkElementFactory(typeof(Image));

            // Set the binding for Image Source property using the converter
            var binding = new Binding(target)
            {
                Mode = BindingMode.TwoWay,
                Converter = (IValueConverter)Application.Current.Resources["BlobToImageSourceConverter"]
                //Converter = (IValueConverter)Application.Current.Resources["ImagePathConverter"]
            };
            imageFactory.SetBinding(Image.SourceProperty, binding);

            // Set Image properties like Width, Height, and Stretch
            imageFactory.SetValue(Image.WidthProperty, 90.0);
            imageFactory.SetValue(Image.HeightProperty, 90.0);
            imageFactory.SetValue(Image.StretchProperty, Stretch.Uniform);

            return imageFactory;
        }
        /// <summary>
        /// Registers a global resource for converting a Blob (binary large object) to an `ImageSource` in the application's resource dictionary.
        /// This method checks if the "BlobToImageSourceConverter" is already registered in the application resources.
        /// If it is not registered, it creates a new instance of `BlobToImageSourceConverter` and adds it to the application's resources.
        /// 
        /// This converter is typically used in data-binding scenarios where binary image data (e.g., from a database or file storage)
        /// needs to be displayed as an image in a WPF application. The converter takes the raw Blob data and converts it into an 
        /// `ImageSource`, which can then be used in UI elements like `Image` controls.
        /// 
        /// The `RegisterBlobToImage` method ensures that the converter is available globally in the application without the need 
        /// to instantiate it repeatedly in different parts of the application. This helps in maintaining consistency and 
        /// optimizing memory usage by using a single instance of the converter throughout the application.
        /// 
        /// Key Functionality:
        /// 1. **Check for Existing Resource**: Before creating a new instance of the converter, the method checks if it is already 
        ///    registered in the application's resources to avoid duplication and unnecessary object creation.
        /// 2. **Converter Instantiation**: If the converter is not registered, the method instantiates a new `BlobToImageSourceConverter`.
        /// 3. **Adding to Resources**: The newly created converter is added to the `Application.Current.Resources` dictionary, 
        ///    making it available globally for data binding operations.
        /// 
        /// Use Case:
        /// This method is used when an application needs to bind image data stored as blobs (e.g., in a database) to image controls 
        /// in the UI. The converter allows the raw binary data to be transformed into a format that can be displayed in the user interface.
        /// </summary>
        public static void RegisterBlobToImage()
        {
            // First, check if the resource dictionary of the current application already contains the key "BlobToImageSourceConverter".
            // This ensures that the converter is not added more than once and helps prevent redundant instances of the same object.
            // The `Contains` method checks for the existence of the key in the global resources of the application, which is a collection of resources
            // that can be shared and accessed globally throughout the application's UI.
            if (!Application.Current.Resources.Contains("BlobToImageSourceConverter"))
            {
                // If the converter is not already registered, we proceed to create a new instance of the BlobToImageSourceConverter.
                // The BlobToImageSourceConverter is responsible for converting binary image data (BLOBs) into an ImageSource, which can be displayed
                // on an Image control within the UI. The converter is essential when we need to take raw binary image data, for example from a database
                // or a file, and display it in a format that WPF can use to render an image on screen.
                var blobToImageSourceConverter = new BlobToImageSourceConverter();

                // After creating the new instance of the converter, it is added to the application's resource dictionary.
                // The Add method registers the converter instance in the application's resources, making it globally available.
                // The key "BlobToImageSourceConverter" is used to store the instance, allowing us to reference it anywhere in the application.
                // This enables developers to access the converter from any part of the application without needing to create new instances,
                // promoting reusability and efficiency.
                Application.Current.Resources.Add("BlobToImageSourceConverter", blobToImageSourceConverter);

                // The resource dictionary of an application is a centralized location where we can store reusable resources such as styles, 
                // templates, and converters. By adding the converter here, we ensure that it can be accessed from XAML files or other parts of the code
                // where it may be required. It is also a way to enforce separation of concerns and improve maintainability, as all references 
                // to the converter will be handled centrally.
                // This reduces the need to hard-code the converter in multiple places and allows the converter to be reused across different pages or views.

                // The converter will be available in XAML for use in data binding scenarios. 
                // For example, you can bind the `Source` property of an `Image` control to a binary data property and apply this converter:
                // <Image Source="{Binding Path=ImageData, Converter={StaticResource BlobToImageSourceConverter}}"/>
                // This would automatically convert the binary image data in `ImageData` to an `ImageSource`, making it ready for display.
            }
            // If the converter is already registered, no further action is taken. The method exits without making changes to the resource dictionary.
            // This ensures that the application doesn't perform unnecessary operations and maintains a single instance of the converter.
            // This check also prevents accidental overwriting of the existing converter, ensuring that any modifications or customizations 
            // to the converter are handled appropriately.
        }
        /// <summary>
        /// The baseUri is a globally accessible URI that points to the location where the application's images or other resources
        /// are stored. The URI is read from the application's resources at runtime. The value is stored as a static readonly field,
        /// ensuring that it remains unchanged throughout the application's lifecycle.
        /// 
        /// This base URI is used for resolving relative URIs in the application, especially when working with image resources or
        /// other assets that reside in a common location (like a folder). The base URI typically points to a directory, and paths
        /// for specific resources (like images) are appended to this base URI.
        /// 
        /// For example, if you have an image stored at "Resources/Images/logo.png", the application can combine the base URI with
        /// the relative path to form the complete URI for the image.
        /// 
        /// Usage example:
        /// - If your images are stored in a folder relative to the base URI, this property will provide the foundational path
        ///   that can be used to reference any of the images within that folder.
        /// </summary>
        public static readonly Uri baseUri = (Uri)Application.Current.Resources["BaseImageUri"];
        /// <summary>
        /// The localizedStrings dictionary is used to store strings that will be displayed in the user interface based on the 
        /// selected language or culture. This is part of the localization system for the application.
        /// 
        /// The dictionary is populated with key-value pairs, where the key is a unique identifier for a particular text string,
        /// and the value is the actual localized string that should be displayed in the UI. By using a dictionary, the application
        /// can easily access and update UI text dynamically based on the user's language preference.
        /// 
        /// For example, a dictionary entry might look like this:
        /// - Key: "Greeting"
        /// - Value: "Hello" (in English) or "Hola" (in Spanish)
        /// 
        /// This allows the UI to be flexible and change dynamically based on the language selected by the user, which is important
        /// for supporting multiple languages and regional formats.
        /// 
        /// The dictionary can be loaded from resources, a database, or a file, and is generally initialized when the application
        /// starts or when the language is changed. Once the dictionary is populated, it can be used to bind localized strings to 
        /// UI controls such as TextBlocks, Buttons, and Labels in XAML files, ensuring that the correct translation is displayed
        /// to the user based on their preferences.
        /// </summary>
        public static Dictionary<string, string> localizedStrings;
        /// <summary>
        /// This method converts a Base64-encoded string into a <see cref="BitmapImage"/> object.
        /// It is commonly used in scenarios where image data is embedded in a textual format, such as in web applications, 
        /// APIs, or database entries, and you need to convert that data into an image that can be displayed in a WPF application.
        /// 
        /// Base64 encoding is frequently used for transferring image data through text-based mediums (such as JSON, XML, or HTML), 
        /// but Base64 strings need to be decoded before they can be rendered as images in WPF. This method handles that decoding and 
        /// provides a WPF-compatible <see cref="BitmapImage"/> object for rendering purposes.
        /// 
        /// The method follows a series of clear steps:
        /// 1. The input Base64 string is converted into an array of bytes. The Base64 string represents binary data in an ASCII string format, 
        ///    which is a common method for encoding binary data for transmission over text-based protocols or for storing in text files.
        /// 2. A memory stream is created from the byte array, which acts as an in-memory representation of the binary data, so that it can be accessed 
        ///    by other components, such as WPF controls, which expect data to be in stream format.
        /// 3. A new instance of <see cref="BitmapImage"/> is created. The <see cref="BitmapImage"/> is a WPF-specific class that allows you to 
        ///    display images in a way that integrates seamlessly with WPF’s rendering pipeline.
        /// 4. The memory stream containing the decoded image data is assigned to the <see cref="StreamSource"/> property of the BitmapImage.
        ///    This enables the BitmapImage to read and load the image data directly from the stream. The stream is handled in-memory, so there is no need 
        ///    for file I/O, making this method efficient for loading images from strings.
        /// 5. The <see cref="CacheOption"/> property is set to <see cref="BitmapCacheOption.OnLoad"/>, which instructs WPF to load the image into memory 
        ///    when the <see cref="BitmapImage"/> is first created. This ensures that the image is fully loaded and cached, ready for immediate use.
        /// 6. The initialization process is completed with <see cref="EndInit()"/>, which finalizes the creation of the image and ensures that it can now 
        ///    be used in the WPF interface.
        /// 
        /// This method is particularly useful when working with embedded images or when images need to be dynamically created from data that 
        /// is transmitted or stored in Base64 format. For example, you might receive a Base64-encoded image string from an API call, 
        /// or an image might be stored as Base64 in a database, and you would want to display it in your application’s user interface.
        /// 
        /// Example of using this method:
        /// <code>
        /// string base64String = "iVBORw0KGgoAAAANSUhEUgAA...";  // Example Base64 string representing an image.
        /// BitmapImage image = Base64ToBitmapImage(base64String);
        /// imageControl.Source = image;  // Assign to an Image control in WPF.
        /// </code>
        /// </summary>
        /// <param name="base64String">A Base64-encoded string representing the image data. This string must be a valid Base64 encoding of the image data.
        /// Base64 encoding is typically used to store binary data in an ASCII string format, which is useful for embedding images in text-based formats like JSON or XML.</param>
        /// <returns>A <see cref="BitmapImage"/> object that can be displayed in WPF controls like <see cref="Image"/>. The method returns a fully-loaded BitmapImage
        /// that can be used directly in the UI after the Base64 string is decoded and the image is loaded into memory.</returns>
        public static BitmapImage Base64ToBitmapImage(string base64String)
        {
            // Convert the Base64 string to a byte array. Base64 is a way to represent binary data in ASCII string format.
            // The Base64 string is decoded into its original binary form (byte[]), which is what the image is actually made of.
            // Without this conversion, the Base64 string cannot be directly used as an image.
            byte[] imageBytes = Convert.FromBase64String(base64String);

            // Use a MemoryStream to store the byte array in memory. A MemoryStream is a stream that uses memory as its backing store.
            // This allows the byte data (which represents the image) to be treated as a stream, which is required by the BitmapImage.
            // The MemoryStream provides a way for the BitmapImage to read the binary data without requiring a file on disk.
            using (var memoryStream = new System.IO.MemoryStream(imageBytes))
            {
                // Create a new BitmapImage object. This object will represent the image and can be displayed in WPF controls.
                var bitmapImage = new BitmapImage();

                // Begin the initialization of the BitmapImage. This step prepares the BitmapImage for loading data.
                // It marks the start of the process of setting up the image data.
                bitmapImage.BeginInit();

                // Set the StreamSource property to the memory stream. This is where the BitmapImage will read its image data from.
                // The StreamSource must be a stream that contains the image data, and here we use the MemoryStream created above.
                bitmapImage.StreamSource = memoryStream;

                // Set the CacheOption to OnLoad. This ensures that the image is fully loaded into memory when it is first initialized.
                // This is useful for improving performance when you need the image to be ready for immediate use.
                bitmapImage.CacheOption = BitmapCacheOption.OnLoad;

                // Finalize the initialization of the BitmapImage. This completes the setup, and now the image is loaded into memory and can be used.
                bitmapImage.EndInit();

                // Return the fully initialized BitmapImage. This BitmapImage object can now be used in WPF controls, such as an Image control.
                return bitmapImage;
            }
        }
        /// <summary>
        /// This generic method searches the visual tree for the first parent of the specified type <typeparamref name="T"/>
        /// starting from a given child element. It traverses up the visual tree hierarchy, looking for a parent that is
        /// of the specified type. This can be useful in scenarios where you need to find a specific type of parent control,
        /// such as finding a container or a parent of a certain type, which may not be directly accessible from the child element.
        /// 
        /// The method works by starting from the given child element, and it uses the <see cref="VisualTreeHelper.GetParent"/>
        /// method to navigate up the visual tree, checking each parent element to see if it matches the specified type <typeparamref name="T"/>.
        /// The search continues until a matching parent is found or the root of the visual tree is reached (when <see cref="VisualTreeHelper.GetParent"/>
        /// returns null).
        /// 
        /// This method is particularly useful in scenarios where a child element (such as a button, label, or any other control)
        /// needs to reference or interact with its parent, but the specific parent element is unknown or dynamic. For example, 
        /// if you have a control that needs to perform actions based on its container or a specific parent control (e.g., a 
        /// <see cref="Window"/> or <see cref="Grid"/>), this method can help find the appropriate parent object without the need
        /// to hardcode parent references or rely on parent-child relationships that are difficult to track in a complex UI structure.
        /// 
        /// The method’s generic parameter <typeparamref name="T"/> allows you to specify any type of parent control, making it 
        /// reusable for different parent types in various scenarios, providing a flexible way to locate the parent control of a 
        /// child control in the visual tree.
        /// 
        /// Example Usage:
        /// <code>
        /// Button childButton = ...; // A button in the visual tree.
        /// Grid parentGrid = FindParent<Grid>(childButton);
        /// if (parentGrid != null)
        /// {
        ///     // Do something with the parent grid
        /// }
        /// </code>
        /// </summary>
        /// <typeparam name="T">The type of the parent element to search for in the visual tree.</typeparam>
        /// <param name="child">The child element whose parent is being searched for.</param>
        /// <returns>Returns the first parent of the specified type <typeparamref name="T"/>, or null if no matching parent is found.</returns>
        public static T FindParent<T>(DependencyObject child) where T : DependencyObject
        {
            // Retrieve the parent of the current child element in the visual tree.
            // VisualTreeHelper.GetParent(child) returns the parent of the child in the visual tree.
            DependencyObject parentObject = VisualTreeHelper.GetParent(child);

            // Traverse up the visual tree, checking each parent until we find one that is of the specified type T
            // or until there are no more parents (when parentObject becomes null).
            while (parentObject != null && parentObject is not T)
            {
                // Move up one level in the visual tree by retrieving the parent of the current parent.
                // This is done iteratively until we find a parent of the correct type or reach the root of the tree.
                parentObject = VisualTreeHelper.GetParent(parentObject);
            }

            // If a parent of type T is found, return it; otherwise, return null.
            // This is done using a safe cast, so if the parent is not of type T, it will return null.
            return parentObject as T;
        }
        /// <summary>
        /// Creates a new instance of a <see cref="TextBox"/> and positions it on a <see cref="Canvas"/>.
        /// This method is generic and works for any type <typeparamref name="T"/>, which is expected to have a property
        /// that can be bound to the <see cref="TextBox"/>'s `Text` property. The <see cref="TextBox"/> is dynamically created,
        /// bound to a property of the specified <typeparamref name="T"/>, and placed at a specific location on the screen.
        /// 
        /// The method provides an easy way to create and position a <see cref="TextBox"/> for user input, such as for
        /// editing properties of an object, while using data binding to ensure that changes in the <see cref="TextBox"/>'s
        /// text are reflected in the underlying object and vice versa.
        /// 
        /// The <see cref="CreateTextBox"/> method is designed to be flexible. It allows for binding to any property of
        /// the `selectedItem` object, as long as that property is a suitable target for a `TextBox` binding. It also provides
        /// customization options for the position and the binding, making it adaptable to various UI scenarios.
        /// 
        /// Example Usage:
        /// <code>
        /// var selectedBeam = new BeamData(); // Example selected item
        /// var textBox = CreateTextBox(selectedBeam, "BeamLength", 100, 200);
        /// // The TextBox will be positioned at (100, 200) and bound to the "BeamLength" property of selectedBeam
        /// </code>
        /// </summary>
        /// <typeparam name="T">The type of the item being bound to the <see cref="TextBox"/>. It is expected to have a property
        /// that can be bound to the `Text` property of the <see cref="TextBox"/>.</typeparam>
        /// <param name="selectedItem">The item whose property will be bound to the `TextBox`.</param>
        /// <param name="bindItem">The name of the property in <typeparamref name="T"/> that the `TextBox` will bind to.</param>
        /// <param name="leftPosition">The horizontal position of the <see cref="TextBox"/> on the canvas.</param>
        /// <param name="topPosition">The vertical position of the <see cref="TextBox"/> on the canvas.</param>
        /// <returns>A <see cref="TextBox"/> that is created, bound to the selected item, and positioned on the screen.</returns>
        public static TextBox CreateTextBox<T>(T selectedItem, string bindItem, double leftPosition, double topPosition) where T : new()
        {
            // Create a new instance of TextBox and set some basic properties for size and appearance.
            // The width and height are specified as per the typical size for text input.
            TextBox beamTextBox = new TextBox
            {
                Width = 30, // Specifies the width of the TextBox (30 pixels)
                Height = 20, // Specifies the height of the TextBox (20 pixels)
                FontSize = 10 // Specifies the font size inside the TextBox (10 units)
            };

            // Set the DataContext for the TextBox to the selectedItem.
            // This binds the data context of the TextBox to the selectedItem (e.g., a beam object),
            // allowing for easy data binding to the selectedItem's properties.
            beamTextBox.DataContext = selectedItem;

            // Create a new Binding for the TextBox's Text property.
            // This binding will bind the TextBox's `Text` property to a property of the selectedItem.
            // The property name is passed as the bindItem parameter.
            Binding binding = new Binding(bindItem)
            {
                Mode = BindingMode.TwoWay, // Binding mode is set to TwoWay, meaning updates will propagate in both directions
                UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged // Trigger updates when the property changes
            };

            // Apply the binding to the TextBox's Text property.
            // This ensures that the TextBox displays the value of the bound property and updates that property when the user modifies the text.
            beamTextBox.SetBinding(TextBox.TextProperty, binding);

            // Position the TextBox on a Canvas using the leftPosition and topPosition parameters.
            // Canvas.SetLeft and Canvas.SetTop specify the exact location of the TextBox within the Canvas.
            Canvas.SetLeft(beamTextBox, leftPosition); // Horizontal position
            Canvas.SetTop(beamTextBox, topPosition); // Vertical position (placing it slightly below the beam)

            // Return the newly created and positioned TextBox so that it can be added to the visual tree.
            return beamTextBox;
        }
        /// <summary>
        /// This method checks if the provided <see cref="TextBox"/> control has its `Text` property set to either 
        /// an empty string, `null`, or the string `"0"`. If any of these conditions are met, the `Text` property 
        /// of the <see cref="TextBox"/> is updated with the specified value.
        ///
        /// This method serves as a safety mechanism to ensure that the user does not accidentally leave a text field 
        /// in an invalid or undesirable state. Specifically, it handles cases where an input field might be left empty 
        /// or mistakenly populated with the value `"0"`, which could either be invalid or not useful for the intended purpose.
        /// 
        /// Typically, this kind of validation is applied in forms where certain fields are required to have meaningful 
        /// data, and leaving the field empty or with a default "0" is not an acceptable input. For instance, this method 
        /// could be used to set a default value for a field when a user forgets to input their data, ensuring that the field 
        /// always contains a valid value.
        /// 
        /// This method is particularly useful in scenarios where user interaction is involved, and it ensures that certain 
        /// form fields are never left blank or populated with a value that could lead to issues down the line. It also ensures 
        /// that a text box's content is initialized correctly without requiring the user to manually set the text.
        ///
        /// Example usage:
        /// <code>
        /// // Here, if the TextBox's text is either empty or contains "0", it will be replaced with "DefaultText"
        /// SetTextIfEmptyOrZero(myTextBox, "DefaultText");
        /// </code>
        /// </summary>
        /// <param name="textBox">The <see cref="TextBox"/> whose `Text` property will be checked and potentially updated.</param>
        /// <param name="value">The value to set the `Text` property to if the `TextBox` is empty or contains the string "0".</param>
        public static void SetTextIfEmptyOrZero(TextBox textBox, string value)
        {
            // First, we check if the TextBox's `Text` is either null, empty or equals "0"
            // This is done to ensure that we're not replacing a legitimate, valid input with a default value unintentionally.
            // If the TextBox is empty or contains "0", we will replace it with the provided `value`.
            // We are also taking care of edge cases, where the user might leave the field empty or mistakenly input "0",
            // which might not be a valid value for this particular field.

            if (string.IsNullOrEmpty(textBox.Text) || textBox.Text == "0")
            {
                // If the TextBox is empty or has the value "0", we set it to the specified `value`.
                // The assumption here is that "0" or empty input are not valid, and a proper value needs to be populated.
                // The `value` parameter might be something meaningful like a default label or placeholder text,
                // ensuring that the TextBox has a valid value to avoid any processing issues later in the workflow.

                textBox.Text = value;  // Setting the TextBox's Text to the provided default value.
            }
            // If the TextBox already contains a valid value (not null, empty, or "0"), we leave it unchanged.
            // In this case, the user's input is considered valid, and no further action is required.
        }
        /// <summary>
        /// This method validates whether the given input string is a valid numeric value or a valid mathematical formula.
        /// The validation is performed in two stages:
        /// 1. The method first checks if the input is a valid number. If the input can be parsed to a numeric value, it returns `true`.
        /// 2. If the input is not a valid number, the method then attempts to evaluate it as a mathematical formula (e.g., "5+3", "12/4").
        ///    If the formula can be computed successfully and results in a valid numeric value, the method returns `true`.
        ///    If the formula cannot be evaluated or results in a non-numeric value, the method returns `false`.
        /// 
        /// This method is useful for scenarios where user input needs to be validated for numeric values or mathematical expressions.
        /// It can be used in forms, calculators, or any application that requires validating numbers or simple formulas entered by users.
        /// 
        /// Example usage:
        /// <code>
        /// bool isValid = IsValidFormulaOrNumber("5+3"); // returns true
        /// bool isValid = IsValidFormulaOrNumber("12/4"); // returns true
        /// bool isValid = IsValidFormulaOrNumber("12345"); // returns true
        /// bool isValid = IsValidFormulaOrNumber("12*abc"); // returns false
        /// bool isValid = IsValidFormulaOrNumber(" "); // returns false
        /// </code>
        /// </summary>
        /// <param name="input">The string to be validated. This can either be a number or a mathematical formula.</param>
        /// <returns>
        /// Returns `true` if the input is a valid number or a valid formula that evaluates to a number, otherwise returns `false`.
        /// </returns>
        public static bool IsValidFormulaOrNumber(string input)
        {
            // Check if the input is null, empty, or contains only white-space characters.
            // If so, the input is considered invalid, and the method returns false.
            if (string.IsNullOrWhiteSpace(input))
                return false;

            // Check if the input can be parsed into a valid number using TryParse.
            // This covers cases where the input is a straightforward numeric value (e.g., "12345", "-2.5").
            // If parsing succeeds, the input is a valid number, and we return true.
            if (double.TryParse(input, NumberStyles.Float, CultureInfo.InvariantCulture, out _))
                return true;

            // If the input is not a valid number, we attempt to evaluate it as a formula.
            // The formula could be an expression such as "5+3", "12/4", etc.
            // The method uses a DataTable to evaluate the expression as a formula.
            try
            {
                // The DataTable.Compute method evaluates the string as a formula and returns the result.
                var result = new DataTable().Compute(input, null);

                // After computing the formula, we check if the result can be parsed as a numeric value.
                // This ensures that the result of the formula is actually a valid number (e.g., "5+3" should result in 8).
                return double.TryParse(result?.ToString(), NumberStyles.Float, CultureInfo.InvariantCulture, out _);
            }
            catch
            {
                // If any error occurs during the formula evaluation (e.g., invalid syntax or non-numeric result),
                // the method catches the exception and returns false, indicating that the input is not a valid formula.
                return false; // Invalid formula or computation error
            }
        }
        /// <summary>
        /// Generates a unique identifier based on the current timestamp in UTC time.
        /// This method uses the Unix time (the number of milliseconds that have elapsed since January 1, 1970) 
        /// to produce a unique ID that is positive and relatively unique, 
        /// depending on when the method is called.
        /// 
        /// The method converts the current time (measured in milliseconds) into a signed 64-bit integer 
        /// representing the number of milliseconds that have passed since the Unix epoch (1970-01-01T00:00:00Z). 
        /// This value is then cast to a 32-bit integer and its absolute value is taken to ensure that the resulting ID is positive.
        /// This approach makes use of the fact that the number of milliseconds since Unix epoch is always increasing.
        /// 
        /// The ID generated is likely unique for every call, but it is important to note that it does not guarantee uniqueness 
        /// beyond the timestamp resolution (milliseconds), so it may not be suitable for scenarios requiring cryptographically 
        /// strong unique identifiers or global uniqueness across distributed systems.
        /// </summary>
        /// <returns>
        /// An integer representing a unique identifier based on the current timestamp in milliseconds.
        /// The ID is always positive because the absolute value of the timestamp is used.
        /// </returns>
        public static int GenerateUniqueId()
        {
            // Use the absolute value of the current timestamp to ensure the ID is positive.
            // The `ToUnixTimeMilliseconds()` method returns the number of milliseconds since the Unix epoch.
            // The Math.Abs() ensures that the resulting ID is a positive integer.
            return Math.Abs((int)DateTimeOffset.UtcNow.ToUnixTimeMilliseconds());
        }
        public static long ID = GenerateUniqueId();
        /// <summary>
        /// This method creates a custom `ControlTemplate` for a `RadioButton` with a transparent background and border.
        /// It defines the visual structure of the `RadioButton`, customizing how it appears without any visible background or border.
        /// The control template is designed to allow for a highly customizable appearance while ensuring that the `RadioButton`'s 
        /// functionality remains intact.
        /// 
        /// The method works by using `FrameworkElementFactory` to build a visual tree for the `RadioButton`. This visual tree consists 
        /// of a `Border` with a transparent background and border, and a `ContentPresenter` that will display the content of the 
        /// `RadioButton` (e.g., text or other visuals). The `ControlTemplate` allows the `RadioButton`'s appearance to be modified 
        /// without altering its internal logic or behavior.
        /// 
        /// The resulting `ControlTemplate` is typically applied to a `RadioButton` to change its look without affecting its 
        /// functionality. By making the background and border transparent, the `RadioButton` will appear invisible until it is 
        /// interacted with or has a visual change applied (e.g., when selected).
        /// </summary>
        /// <returns>
        /// A `ControlTemplate` object that defines a transparent `RadioButton` with no visible background or border.
        /// This template can be applied to any `RadioButton` to give it the specified transparent appearance.
        /// </returns>
        public static ControlTemplate CreateTransparentTemplate()
        {
            // Create a new ControlTemplate for the RadioButton control.
            // This ControlTemplate will define how the RadioButton is visually rendered.
            ControlTemplate template = new ControlTemplate(typeof(RadioButton));

            // Create a FrameworkElementFactory for a Border element.
            // The Border will act as the outermost visual element of the RadioButton in the template.
            FrameworkElementFactory border = new FrameworkElementFactory(typeof(Border));

            // Set the background of the Border to be transparent.
            // This ensures that the Border does not have any visible background color.
            border.SetValue(Border.BackgroundProperty, Brushes.Transparent);

            // Set the border brush of the Border to be transparent.
            // This removes any visible border outline from the RadioButton.
            border.SetValue(Border.BorderBrushProperty, Brushes.Transparent);

            // Create a FrameworkElementFactory for a ContentPresenter element.
            // The ContentPresenter will hold and display the content (e.g., text or visuals) of the RadioButton.
            FrameworkElementFactory contentPresenter = new FrameworkElementFactory(typeof(ContentPresenter));

            // Set the horizontal alignment of the ContentPresenter to be centered within the Border.
            // This ensures that any content within the RadioButton is horizontally centered.
            contentPresenter.SetValue(ContentPresenter.HorizontalAlignmentProperty, HorizontalAlignment.Center);

            // Set the vertical alignment of the ContentPresenter to be centered within the Border.
            // This ensures that the content is vertically centered as well.
            contentPresenter.SetValue(ContentPresenter.VerticalAlignmentProperty, VerticalAlignment.Center);

            // Append the ContentPresenter as a child of the Border element.
            // This establishes the visual hierarchy where the Border is the parent and the ContentPresenter
            // is the child that displays the RadioButton's content.
            border.AppendChild(contentPresenter);

            // Set the visual tree of the ControlTemplate to be the Border element.
            // This ensures that the visual structure of the RadioButton is based on the Border with the centered content.
            template.VisualTree = border;

            // Return the custom ControlTemplate.
            // The template can now be applied to a RadioButton to give it the desired transparent appearance.
            return template;
        }
        /// <summary>
        /// This method recursively searches the visual tree of a given parent `DependencyObject` for the first child that matches the specified type `T`.
        /// The visual tree is a hierarchical structure representing the visual elements in a WPF application, and the method navigates through it
        /// to locate the desired element type. If a matching child of type `T` is found, it is returned; otherwise, the method continues to search
        /// deeper levels of the visual tree.
        /// 
        /// A key point to note is that the method stops searching once it finds the first matching child, meaning it returns the first instance
        /// of type `T` that it encounters in the visual hierarchy. This can be particularly useful when you have a complex UI layout and want to
        /// locate a specific type of control (e.g., a `TextBox`, `Button`, `Label`) nested within other UI elements.
        /// 
        /// This method uses a **depth-first search (DFS)** approach, meaning it explores the deepest children first before moving to siblings.
        /// As the method traverses through the tree, it checks each visual child to see if it matches the type `T`, and if a match is found,
        /// it is immediately returned to the caller.
        /// 
        /// Example usage of this method would be:
        /// <code>
        /// var button = FindVisualChild<Button>(parentElement); // Finds the first Button inside `parentElement`.
        /// </code>
        /// 
        /// The method is generic and can work with any subclass of `DependencyObject`, making it flexible to search for any visual element
        /// that is part of the visual tree.
        ///
        /// If no child of the specified type is found in the tree, the method will return `null`. It is important to handle the case
        /// where `null` is returned, indicating no match was found for the specified type.
        ///
        /// </summary>
        /// <param name="parent">The `DependencyObject` whose visual children will be searched. This is typically a container element
        /// such as a `Grid`, `Panel`, or `UserControl`, but can also be any object that participates in the visual tree.</param>
        /// <typeparam name="T">The type of the visual child to search for. This type must be a subclass of `DependencyObject` (such as
        /// `Button`, `TextBox`, etc.). The method will return the first visual child of this specified type that it finds.</typeparam>
        /// <returns>
        /// This method returns the first visual child of type `T` found in the visual tree of the `parent`. If no such child exists,
        /// the method returns `null`. The return value can be used for further operations, such as manipulating or reading properties
        /// of the child control.
        /// </returns>
        public static T FindVisualChild<T>(DependencyObject parent) where T : DependencyObject
        {
            // Loop through all the children of the given parent `DependencyObject` using VisualTreeHelper.
            // VisualTreeHelper.GetChildrenCount retrieves the total number of direct children for the current `parent`.
            // This allows us to iterate through each child in the current parent’s visual tree.
            for (int i = 0; i < VisualTreeHelper.GetChildrenCount(parent); i++)
            {
                // Get the child at index `i` in the visual tree.
                var child = VisualTreeHelper.GetChild(parent, i);

                // Check if the child is of the expected type `T`. If the child is of type `T`, return it.
                // This ensures that we immediately return the first matching child and stop further searching.
                if (child is T)
                {
                    // Cast the child to type `T` and return it as the result of the method.
                    return (T)child;
                }
                else
                {
                    // If the child is not of type `T`, we recursively search through this child's children.
                    // This is crucial when the child itself is a container (like a `Grid` or `StackPanel`) that holds other visual elements.
                    var foundChild = FindVisualChild<T>(child);

                    // If a matching child is found through the recursion, return it immediately.
                    // The method will return the first child it encounters that matches the type `T`.
                    if (foundChild != null)
                    {
                        return foundChild;
                    }
                }
            }

            // If no child of type `T` is found after searching all the children and their descendants,
            // the method returns `null`, indicating that no matching child exists in the visual tree.
            return null;
        }
        /// <summary>
        /// This method recursively finds all visual children of a given `DependencyObject` that are of a specific type.
        /// The method leverages the Visual Tree Helper to traverse all child elements within the visual tree and yields those
        /// that match the provided type parameter `T`.
        /// 
        /// The visual tree is the hierarchy of all the visual elements in the UI. This method allows you to search through the
        /// visual tree to find specific types of elements, such as finding all `TextBox` elements or `Button` elements within
        /// a container like a `StackPanel` or `Grid`.
        /// 
        /// The method uses recursion to traverse each child of the current `DependencyObject` and applies a type check on each
        /// child. If the child is of the specified type `T`, it is yielded as part of the result.
        /// 
        /// Example Usage:
        /// <code>
        /// var buttons = FindVisualChildren<Button>(someContainer); // Finds all Button controls in someContainer
        /// </code>
        /// </summary>
        /// <param name="depObj">The `DependencyObject` whose visual children will be searched.</param>
        /// <typeparam name="T">The type of the visual children to be found. This should be a subclass of `DependencyObject`.</typeparam>
        /// <returns>
        /// An enumerable collection of visual children of the specified type `T` found within the given `DependencyObject`.
        /// </returns>
        public static IEnumerable<T> FindVisualChildren<T>(DependencyObject depObj) where T : DependencyObject
        {
            // Check if the provided `depObj` is null. If it is, return an empty sequence.
            // This prevents null reference exceptions when attempting to traverse a non-existent object.
            if (depObj == null) yield break;

            // Loop through all the children of the given `depObj` using VisualTreeHelper.
            // VisualTreeHelper.GetChildrenCount gives the number of visual children for the current object.
            for (int i = 0; i < VisualTreeHelper.GetChildrenCount(depObj); i++)
            {
                // Get the child object at index `i` in the visual tree.
                DependencyObject child = VisualTreeHelper.GetChild(depObj, i);

                // If the child is of the expected type `T`, yield it as part of the result.
                // `typedChild` is cast to the type `T` if the check passes.
                if (child is T typedChild)
                    yield return typedChild;

                // Recursively search the children of the current child object.
                // This ensures that the search goes deep into the entire visual tree.
                // For example, if the child is a container like a StackPanel, it will search its own children as well.
                foreach (T childOfChild in FindVisualChildren<T>(child))
                    yield return childOfChild;
            }
        }
        public static void ShowErrorMessage(Exception ex)
        {
            MessageBox.Show(
                $"エラーが発生しました: {ex.Message}",
                "処理エラー",
                MessageBoxButton.OK,
                MessageBoxImage.Error
            );
        }
    }
    public static class RectangleHelpers
    {
        // Factor Property
        public static readonly DependencyProperty FactorProperty =
            DependencyProperty.RegisterAttached(
                "Factor",
                typeof(double),
                typeof(RectangleHelpers),
                new PropertyMetadata(1.0) // Default value
            );

        public static void SetFactor(DependencyObject element, double value)
        {
            element.SetValue(FactorProperty, value);
        }

        public static double GetFactor(DependencyObject element)
        {
            return (double)element.GetValue(FactorProperty);
        }

        // GroupID Property
        public static readonly DependencyProperty GroupIDProperty =
            DependencyProperty.RegisterAttached(
                "GroupID",
                typeof(int),
                typeof(RectangleHelpers),
                new PropertyMetadata(0) // Default value
            );

        public static void SetGroupID(DependencyObject element, int value)
        {
            element.SetValue(GroupIDProperty, value);
        }

        public static int GetGroupID(DependencyObject element)
        {
            return (int)element.GetValue(GroupIDProperty);
        }
    }
    /// <summary>
    /// The <see cref="Blob"/> class encapsulates binary data as a byte array. This class serves as a wrapper for a raw byte array, providing 
    /// utility methods to manage and convert the underlying data. It is designed to handle the manipulation of binary data in a more 
    /// structured and object-oriented way, as opposed to working directly with byte arrays in code. A Blob typically represents 
    /// unstructured binary data, such as images, files, or streams, that are often used in applications dealing with large datasets or media content.
    /// 
    /// This class includes the following features:
    /// <list type="bullet">
    ///     <item>
    ///         <description>Encapsulation of raw binary data in the <see cref="Data"/> property. The binary data can be easily accessed, 
    ///         converted, or manipulated through this class.</description>
    ///     </item>
    ///     <item>
    ///         <description>A constructor for initializing the <see cref="Blob"/> object with a byte array, with a safeguard against null 
    ///         values (defaults to an empty byte array if the input data is null).</description>
    ///     </item>
    ///     <item>
    ///         <description>A method to convert the Blob object back to its raw byte array using the <see cref="ToArray"/> method. This 
    ///         is useful for scenarios where you need to retrieve the original data for storage, transmission, or further processing.</description>
    ///     </item>
    ///     <item>
    ///         <description>A static method <see cref="FromByteArray"/> that creates a <see cref="Blob"/> object from an existing byte array, 
    ///         providing an easy way to instantiate a Blob object from binary data directly.</description>
    ///     </item>
    /// </list>
    /// 
    /// The <see cref="Blob"/> class is useful in scenarios where binary data needs to be passed around in an object-oriented manner, such as:
    /// <list type="bullet">
    ///     <item>
    ///         <description>Handling file uploads or downloads, where files are transferred as raw byte arrays.</description>
    ///     </item>
    ///     <item>
    ///         <description>Working with media content (e.g., images, audio, video), where binary data representations are needed for processing 
    ///         and manipulation.</description>
    ///     </item>
    ///     <item>
    ///         <description>Transferring or storing data in a serialized format, such as saving data to databases or sending it over network 
    ///         connections.</description>
    ///     </item>
    ///     <item>
    ///         <description>Dealing with unstructured data that doesn't conform to any predefined type, but instead, is represented by raw binary.</description>
    ///     </item>
    /// </list>
    /// 
    /// This class should be used in scenarios where binary data must be encapsulated and worked with in a manner that ensures the integrity of the data.
    /// 
    /// <remarks>
    ///     The class ensures that even if null data is passed to the constructor, an empty byte array is used, thus avoiding potential null 
    ///     reference exceptions when accessing the <see cref="Data"/> property.
    /// 
    ///     It is important to note that this class does not perform any serialization or compression. It merely encapsulates the raw byte array.
    /// </remarks>
    public class Blob
    {
        /// <summary>
        /// Gets or sets the binary data encapsulated within the Blob object.
        /// This property holds the raw byte array that represents the binary data.
        /// The byte array could represent anything from an image, a file, or other types of binary data.
        /// </summary>
        public byte[] Data { get; set; }

        /// <summary>
        /// Initializes a new instance of the <see cref="Blob"/> class with the given binary data.
        /// If the provided byte array is null, the internal <see cref="Data"/> property is initialized as an empty byte array.
        /// This constructor ensures that a valid <see cref="Blob"/> object is always created, even when no binary data is provided.
        /// </summary>
        /// <param name="data">The binary data to encapsulate within the Blob. It is expected to be a byte array.</param>
        public Blob(byte[] data)
        {
            // If the input byte array is null, use an empty byte array to prevent potential NullReferenceException when accessing Data
            Data = data ?? new byte[0]; // Default to empty byte array if data is null
        }

        /// <summary>
        /// Converts the Blob object back to a byte array, which is the raw representation of the binary data encapsulated in the Blob.
        /// This method allows for easy extraction of the underlying data in its native byte array format.
        /// This method is particularly useful when you need to pass the binary data to other components or serialize it for storage/transmission.
        /// </summary>
        /// <returns>A byte array that represents the encapsulated binary data.</returns>
        public byte[] ToArray() => Data;

        /// <summary>
        /// Static method that creates a new <see cref="Blob"/> object from a given byte array.
        /// This static method provides a convenient way to instantiate a Blob object when you already have a byte array.
        /// It allows for clean and direct construction of a Blob without needing to manually instantiate a Blob using the constructor.
        /// </summary>
        /// <param name="data">The byte array to convert into a Blob object.</param>
        /// <returns>A new <see cref="Blob"/> instance containing the given byte array.</returns>
        public static Blob FromByteArray(byte[] data) => new Blob(data);
    }
    /// <summary>
    /// The <see cref="BlobValueConverter"/> class is a custom value converter that facilitates the conversion between a <see cref="Blob"/> 
    /// object and a byte array (<see cref="byte[]"/>) in WPF or other XAML-based applications. This converter is primarily used for data 
    /// binding, enabling seamless conversion of binary data between the <see cref="Blob"/> representation and the byte array form for 
    /// storage, display, or manipulation. It is typically used when binding binary data to UI elements or when working with data that 
    /// requires transformation between these two formats.
    /// 
    /// The <see cref="BlobValueConverter"/> uses the following:
    /// <list type="bullet">
    ///     <item>
    ///         <description>The forward conversion from <see cref="Blob"/> to a byte array, allowing the binary data in a Blob to be 
    ///         easily stored, transmitted, or persisted in byte array format.</description>
    ///     </item>
    ///     <item>
    ///         <description>The reverse conversion from a byte array back to a <see cref="Blob"/>, allowing raw byte data to be wrapped 
    ///         in the Blob class for further processing, access, or manipulation in a structured manner.</description>
    ///     </item>
    /// </list>
    /// 
    /// This converter is useful in scenarios such as:
    /// <list type="bullet">
    ///     <item>
    ///         <description>Binding a Blob object to a property in a data model and storing it in a database or file system as a byte array.
    ///         This conversion ensures the binary data is appropriately stored and retrieved.</description>
    ///     </item>
    ///     <item>
    ///         <description>Displaying raw binary data (such as images or files) in a WPF application while maintaining the structure and 
    ///         manipulation capabilities of the Blob object.</description>
    ///     </item>
    /// </list>
    /// 
    /// This converter extends <see cref="ValueConverter{TSource, TTarget}"/>, which allows for clean conversion between the Blob 
    /// object and byte[] within XAML data binding operations.
    /// </summary>
    public class BlobValueConverter : ValueConverter<Blob, byte[]>
    {
        /// <summary>
        /// Initializes a new instance of the <see cref="BlobValueConverter"/> class.
        /// This constructor sets up the necessary conversion functions for forward and reverse transformations.
        /// The forward conversion transforms a <see cref="Blob"/> object into a byte array, making it ready for storage or transmission.
        /// The reverse conversion turns a byte array into a <see cref="Blob"/> object, enabling the structured handling of binary data.
        /// </summary>
        public BlobValueConverter() : base(
            // Forward conversion: Blob to byte[]
            blob => blob.ToByteArray(),         // Convert Blob to byte[] for storage
                                                // Reverse conversion: byte[] to Blob
            bytes => Blob.FromByteArray(bytes)) // Convert byte[] back to Blob
        { }
    }
    /// <summary>
    /// The <see cref="BlobExtensions"/> class contains extension methods that provide additional functionality for the <see cref="Blob"/> class 
    /// and related data types. These methods enable easy conversion between byte arrays, Blobs, and image sources, as well as the ability 
    /// to render a WPF <see cref="Canvas"/> to a byte array. These extensions are particularly useful in scenarios where binary data needs 
    /// to be handled and manipulated efficiently, such as saving or transferring images, serializing data, or rendering visual elements.
    /// 
    /// This class includes the following key operations:
    /// <list type="bullet">
    ///     <item>
    ///         <description><see cref="ToBlob(byte[])"/>: Converts a byte array to a <see cref="Blob"/> object.</description>
    ///     </item>
    ///     <item>
    ///         <description><see cref="ToByteArray(Blob)"/>: Converts a <see cref="Blob"/> object back to a byte array.</description>
    ///     </item>
    ///     <item>
    ///         <description><see cref="ConvertImageSourceToBlob(ImageSource)"/>: Converts an <see cref="ImageSource"/> to a byte array, 
    ///         specifically targeting the <see cref="BitmapSource"/> for image manipulation.</description>
    ///     </item>
    ///     <item>
    ///         <description><see cref="RenderCanvasToByteArray(Canvas, int, int)"/>: Renders a WPF <see cref="Canvas"/> to a byte array, 
    ///         useful for capturing the visual contents of the canvas as an image.</description>
    ///     </item>
    /// </list>
    /// 
    /// These methods provide high-level abstractions to facilitate working with binary data, image sources, and the WPF canvas in 
    /// a manner that can be easily integrated into applications dealing with graphics, image processing, or binary data storage.
    /// </summary>
    public static class BlobExtensions
    {
        /// <summary>
        /// Converts a byte array to a <see cref="Blob"/> object.
        /// This extension method is used to wrap a byte array into a <see cref="Blob"/> object, which can provide additional 
        /// functionality, such as serialization or manipulation, specific to Blob data.
        /// 
        /// <para>
        /// This is particularly useful when you need to store or manage binary data in a more structured way (using the Blob 
        /// class) while still working with byte arrays at a lower level for storage, transmission, or processing.
        /// </para>
        /// </summary>
        /// <param name="byteArray">The byte array that you want to convert into a Blob.</param>
        /// <returns>A <see cref="Blob"/> object representing the same data contained in the byte array.</returns>
        public static Blob ToBlob(this byte[] byteArray)
        {
            // Wrap the byte array in a Blob object for easier handling
            return new Blob(byteArray); // Convert byte array to Blob
        }

        /// <summary>
        /// Converts a <see cref="Blob"/> object to a byte array.
        /// This extension method retrieves the byte array representation of the data stored within the Blob object.
        /// 
        /// <para>
        /// This is useful when you need to access the raw byte data that was originally wrapped in a Blob object, for instance, 
        /// for serialization, transmission, or storage.
        /// </para>
        /// </summary>
        /// <param name="blob">The Blob object containing binary data that needs to be converted to a byte array.</param>
        /// <returns>A byte array representing the data inside the Blob object.</returns>
        public static byte[] ToByteArray(this Blob blob)
        {
            // Retrieve the raw byte data from the Blob
            return blob.ToArray(); // Convert Blob to byte array using ToArray
        }

        /// <summary>
        /// Converts an <see cref="ImageSource"/> object into a byte array.
        /// This method is specifically designed to handle <see cref="ImageSource"/> objects that can represent images in various 
        /// formats, particularly focusing on the <see cref="BitmapSource"/> type.
        /// 
        /// <para>
        /// This extension method can be useful when you need to process, save, or transmit images in their byte array form, 
        /// such as when working with file I/O or network operations.
        /// </para>
        /// </summary>
        /// <param name="imageSource">The <see cref="ImageSource"/> object (typically a <see cref="BitmapSource"/> or its derived types) 
        /// that needs to be converted into a byte array.</param>
        /// <returns>A byte array representing the image data, or null if the conversion fails.</returns>
        public static byte[] ConvertImageSourceToBlob(ImageSource imageSource)
        {
            // Check if the imageSource is a BitmapSource (the common base type for image sources)
            if (imageSource is not BitmapSource bitmapSource) return null;

            try
            {
                // Create a MemoryStream to hold the image data in byte array format
                using MemoryStream memoryStream = new();

                // Use the PngBitmapEncoder to save the image in PNG format to the memory stream
                new PngBitmapEncoder { Frames = { BitmapFrame.Create(bitmapSource) } }.Save(memoryStream);

                // Return the byte array representing the image
                return memoryStream.ToArray();
            }
            catch (Exception ex)
            {
                // Log the error if the conversion fails
                Debug.WriteLine($"Error converting image: {ex.Message}");
                return null; // Return null to indicate failure
            }
        }

        /// <summary>
        /// Renders a WPF <see cref="Canvas"/> to a byte array.
        /// This method captures the contents of a <see cref="Canvas"/> (which may include UI elements such as shapes, text, or images)
        /// and converts it into a byte array, typically for purposes such as saving, transmitting, or displaying the rendered visual.
        /// 
        /// <para>
        /// This can be useful in scenarios such as saving the contents of a custom canvas drawing or capturing a screenshot of 
        /// the canvas for use in another application.
        /// </para>
        /// </summary>
        /// <param name="canvas">The <see cref="Canvas"/> object whose visual content needs to be rendered to a byte array.</param>
        /// <param name="imageWidth">The desired width of the rendered image.</param>
        /// <param name="imageHeight">The desired height of the rendered image.</param>
        /// <returns>A byte array containing the rendered canvas content, or null if rendering fails.</returns>
        public static byte[] RenderCanvasToByteArray(Canvas canvas, int imageWidth, int imageHeight)
        {
            // Get the actual width and height of the canvas
            int canvasWidth = (int)canvas.ActualWidth;
            int canvasHeight = (int)canvas.ActualHeight;

            // Create a RenderTargetBitmap to render the canvas to an off-screen bitmap
            RenderTargetBitmap bitmap = new RenderTargetBitmap(canvasWidth, canvasHeight, imageWidth, imageHeight, PixelFormats.Pbgra32);

            // Create a DrawingVisual to perform the rendering operation
            DrawingVisual visual = new DrawingVisual();

            using (DrawingContext dc = visual.RenderOpen())
            {
                // Use a VisualBrush to draw the entire canvas into the DrawingContext
                dc.DrawRectangle(new VisualBrush(canvas) { Viewbox = new Rect(0, 0, 1, 1), ViewboxUnits = BrushMappingMode.RelativeToBoundingBox },
                                 null,
                                 new Rect(0, 0, canvasWidth, canvasHeight));
            }

            // Render the visual to the bitmap
            bitmap.Render(visual);

            // Convert the bitmap to a byte array
            return ConvertBitmapToByteArray(bitmap);
        }

        /// <summary>
        /// Converts a <see cref="RenderTargetBitmap"/> to a byte array.
        /// This method saves the bitmap image in PNG format to a memory stream and then returns the resulting byte array.
        /// It is used in conjunction with rendering operations (such as rendering a canvas to an image).
        /// </summary>
        /// <param name="bitmap">The <see cref="RenderTargetBitmap"/> that needs to be converted to a byte array.</param>
        /// <returns>A byte array containing the image data in PNG format.</returns>
        private static byte[] ConvertBitmapToByteArray(RenderTargetBitmap bitmap)
        {
            // Create a PngBitmapEncoder to encode the RenderTargetBitmap as a PNG image
            PngBitmapEncoder encoder = new PngBitmapEncoder();
            encoder.Frames.Add(BitmapFrame.Create(bitmap));

            // Create a MemoryStream to store the byte array representation of the image
            using (MemoryStream memoryStream = new MemoryStream())
            {
                // Save the encoded PNG image to the memory stream
                encoder.Save(memoryStream);

                // Return the byte array containing the image data
                return memoryStream.ToArray();
            }
        }
    }
    /// <summary>
    /// The <see cref="ScaleTransformExtensions"/> class contains extension methods that provide functionality for computing 
    /// scaling factors based on given dimensions. This class is useful in scenarios where scaling an object (such as an image or 
    /// UI element) is required to fit within specific constraints, maintaining the original aspect ratio or applying uniform scaling.
    /// 
    /// The primary method in this class is <see cref="ComputeScalingFactors(double, double, double, double)"/>, which calculates
    /// scaling factors based on a set of input dimensions and desired constraints, and it returns the appropriate scaling factor to 
    /// ensure the object fits within the specified size limits while preserving its aspect ratio.
    /// </summary>
    public static class ScaleTransformExtensions
    {
        /// <summary>
        /// Computes scaling factors for width and height based on maximum allowed dimensions (maxWidth, maxHeight) and 
        /// the required dimensions (requiredWidth, requiredHeight).
        /// 
        /// This method calculates the optimal scaling factor for an object to fit within a specified bounding box while 
        /// preserving its aspect ratio, and applies different scaling depending on which dimension (width or height) requires 
        /// more scaling. The method ensures that the object doesn't exceed the maximum width or height, and it also adjusts 
        /// for cases where only one dimension needs scaling.
        /// 
        /// <para>
        /// The scaling factor is calculated as the minimum of the width and height scale factors. If one dimension requires 
        /// less scaling than the other, the method applies uniform scaling to the larger dimension to preserve the aspect ratio.
        /// </para>
        /// <para>
        /// This method is useful in graphics, image processing, or UI layout scenarios where you need to adjust the size of 
        /// an element (such as an image) while ensuring it fits within a certain boundary, maintaining its proportions.
        /// </para>
        /// </summary>
        /// <param name="maxWidth">The maximum width allowed for the object.</param>
        /// <param name="maxHeight">The maximum height allowed for the object.</param>
        /// <param name="requiredWidth">The required width of the object that needs to be scaled.</param>
        /// <param name="requiredHeight">The required height of the object that needs to be scaled.</param>
        /// <returns>The scaling factor that should be applied to both width and height, ensuring the object fits within the 
        /// maximum allowed dimensions without exceeding them. The value is scaled uniformly where necessary.</returns>
        public static double ComputeScalingFactors(double maxWidth, double maxHeight, double requiredWidth, double requiredHeight)
        {
            // Calculate the individual scale factors for width and height
            double scaleFactorW = Math.Min(maxWidth / requiredWidth, 1.0); // Scale factor for width
            double scaleFactorH = Math.Min(maxHeight / requiredHeight, 1.0); // Scale factor for height

            // Calculate the initial scale factor (multiplying width and height scale factors)
            double scaleFactor = scaleFactorW * scaleFactorH;

            // Apply the final scaling factor based on the conditions
            // If the width scale factor is 1 and height scale factor is not 1, use height's scale factor squared
            // If the height scale factor is 1 and width scale factor is not 1, use width's scale factor squared
            // If both scale factors are not 1, multiply them
            return scaleFactorW = (scaleFactorW == 1 && scaleFactorH != 1) ? scaleFactorH * scaleFactorH :
                           (scaleFactorH == 1 && scaleFactorW != 1) ? scaleFactorW * scaleFactorW :
                           (scaleFactorH != 1 && scaleFactorW != 1) ? scaleFactorH * scaleFactorW : 1;
        }
    }
    /// <summary>
    /// The `FileHelper` class is a utility class designed to provide various helper methods for file operations. 
    /// This class contains static methods that are commonly used when working with files in a C# application. The class is designed to 
    /// simplify and streamline common file-related tasks, such as reading, writing, deleting, moving, renaming, and ensuring directories 
    /// exist before file operations. It also includes methods for working with file paths, managing file system permissions, and 
    /// handling files in a way that ensures proper error handling and logging, which is crucial for robust and error-resilient software.
    ///
    /// <para>
    /// This class is especially useful for simplifying file system operations in an application where multiple tasks such as 
    /// reading files, writing files, or ensuring that directories and file paths are properly set up are common. It removes the need 
    /// to write repetitive and boilerplate code for tasks such as checking if a directory exists before creating it, handling file 
    /// paths, or performing other common file manipulations. The `FileHelper` class will generally be used in cases where multiple 
    /// different parts of the system need to interact with files, such as loading configuration files, saving logs, storing user data, 
    /// or handling any file-based input/output operations.
    ///
    /// <para>
    /// Key responsibilities and functionalities of the `FileHelper` class include:
    /// </para>
    /// 
    /// <list type="bullet">
    ///   <item>Ensuring directories exist before performing file operations like reading or writing files. This prevents errors 
    ///   related to missing directories and ensures that file operations can be executed smoothly.</item>
    ///   <item>Providing utility methods for managing file paths, such as ensuring the file exists, checking for file extensions, 
    ///   and manipulating file paths in a way that prevents errors.</item>
    ///   <item>Providing methods for writing data to files, reading from files, appending data to files, and deleting files. This 
    ///   allows for efficient file I/O operations and automates common tasks, reducing the likelihood of mistakes and duplication of code.</item>
    ///   <item>Enabling the modification of file system permissions to allow or deny specific users or groups access to certain files, 
    ///   ensuring security and proper access control in the application.</item>
    ///   <item>Providing error handling for file I/O operations, ensuring that if an error occurs during a file operation, the error is 
    ///   logged and appropriately handled, preventing crashes or unexpected behavior.</item>
    /// </list>
    ///
    /// <para>
    /// The methods in this class support various scenarios, including working with configuration files, managing temporary files, 
    /// processing large datasets in files, and many more use cases. The methods in the `FileHelper` class help avoid repetitive 
    /// boilerplate code for file operations, ensuring that such operations are easy to implement and maintain throughout the application.
    /// </para>
    ///
    /// <para>
    /// The `FileHelper` class also follows the principle of separation of concerns by allowing the main application logic to focus 
    /// on business functionality while delegating all file-related operations to this dedicated helper class. This makes the code more 
    /// modular, clean, and easier to maintain, as file operations are encapsulated in a single location.
    /// </para>
    /// 
    /// <para>
    /// This class assumes a certain level of file system permissions to perform operations like creating, deleting, or modifying files. 
    /// If the file system permissions are not set correctly, the methods will throw appropriate exceptions, which should be handled 
    /// by the calling code. The methods are designed to be flexible and robust, handling various file system-related scenarios such as 
    /// reading files, writing files, creating directories, and more. If a directory does not exist, the methods will handle the situation 
    /// by creating the necessary directories to ensure file operations can proceed without errors.
    /// </para>
    ///
    /// <para>
    /// **Example Use Case:**
    /// Suppose you're developing an application that requires saving user-generated data to a file. Rather than manually checking if 
    /// the directory exists, ensuring that the file is available for writing, and handling any exceptions that might arise during file 
    /// writing, you can use the `FileHelper` class methods to simplify this process. For instance, the `EnsureDirectoryExists()` method 
    /// can automatically create the directory if it doesn't already exist, and the `WriteTextToFile()` method can handle writing the data 
    /// to the file, ensuring that the file is available and correctly written to. This improves productivity and reduces the chance of errors.
    /// </para>
    /// </summary>
    public static class FileHelper
    {
        /// <summary>
        /// Ensures that the directory at the specified path exists. 
        /// If the directory does not already exist, this method will create it and set the necessary permissions for it.
        /// </summary>
        /// <param name="path">The directory path to be checked and created if it doesn't exist.</param>
        /// <remarks>
        /// This method performs the following steps:
        /// 1. It checks if the directory already exists at the given path using the <see cref="Directory.Exists"/> method.
        /// 2. If the directory doesn't exist, it creates the directory at the specified path using <see cref="Directory.CreateDirectory"/>. 
        ///    This method will also ensure that any intermediate directories that do not exist are created automatically. 
        ///    For instance, if the provided path includes subdirectories that are missing, they will be created as part of this process.
        /// 3. After the directory is created (or if it already exists), the method proceeds to call <see cref="SetDirectoryPermissions"/>. 
        ///    This secondary step ensures that the newly created directory (or existing directory) has the appropriate access permissions, 
        ///    which might involve setting the correct read/write/execute permissions for the user or group that needs access to this directory.
        /// 
        /// The primary goal of this method is to ensure the existence of a directory at the specified path, and to configure its access 
        /// permissions so that it is ready for use by the application. This is particularly useful in scenarios where an application needs
        /// to work with specific directories, such as saving files, logging data, or creating configuration directories, and the 
        /// directory may not exist at runtime.
        /// 
        /// <example>
        /// For instance, the following code checks if a directory exists at a given path and creates it with proper permissions:
        /// <code>
        /// string directoryPath = @"C:\MyApp\Logs";
        /// EnsureDirectoryExists(directoryPath);
        /// </code>
        /// In this example, if the "Logs" directory doesn't exist, it will be created, and any permissions required will be applied.
        /// </example>
        /// </remarks>
        public static void EnsureDirectoryExists(string path)
        {
            // First, check if the directory already exists at the given path using Directory.Exists method.
            // Directory.Exists returns true if the directory already exists, otherwise it returns false.
            if (!Directory.Exists(path))
            {
                // If the directory doesn't exist, create it. Directory.CreateDirectory ensures that the specified directory and
                // any intermediate directories (if they don't exist) will be created. This method will not throw an exception 
                // if the directory already exists, but we are explicitly checking for its existence first.
                Directory.CreateDirectory(path);

                // After the directory is created, it's important to ensure that the necessary permissions are set.
                // This is done by calling the SetDirectoryPermissions method, which may involve adjusting permissions 
                // for user access to the directory (such as read/write permissions for the application or specific users).
                SetDirectoryPermissions(path);
            }
            // If the directory already exists, no action is required and the method completes without making changes.
            // The directory will be used as-is, and the permissions should be already set from prior creation.
        }
        /// <summary>
        /// Sets the directory permissions for the specified directory path by granting full control to the current user.
        /// The current user will be given full control over the directory, allowing them to read, write, modify, and delete files 
        /// within the directory. This method also ensures that any existing directory permissions are preserved while adding the 
        /// new rule for the current user.
        /// </summary>
        /// <param name="path">The full path to the directory for which permissions will be set.</param>
        /// <remarks>
        /// This method performs the following operations:
        /// 1. It initializes a <see cref="DirectoryInfo"/> object for the given path, which allows us to access the directory's 
        ///    metadata and security settings. The <see cref="DirectoryInfo"/> class provides an interface for working with 
        ///    directories, including operations such as reading, writing, and setting access control properties.
        /// 2. The method retrieves the current security settings of the directory using the <see cref="DirectoryInfo.GetAccessControl"/> 
        ///    method. This method returns a <see cref="DirectorySecurity"/> object, which represents the access control list (ACL) 
        ///    for the directory. The ACL contains the rules that define which users or groups have what types of access (read, write, 
        ///    execute, etc.) to the directory.
        /// 3. It then creates a new <see cref="FileSystemAccessRule"/> object, which specifies the type of access rights the current 
        ///    user (identified by <see cref="Environment.UserName"/>) will have. In this case, the current user is given full control 
        ///    over the directory. The rights granted are represented by the <see cref="FileSystemRights.FullControl"/> value, which 
        ///    includes the ability to read, write, delete, and modify files and subdirectories within the specified directory. The 
        ///    <see cref="AccessControlType.Allow"/> value ensures that the rule permits the specified access rights.
        /// 4. The newly created access rule is then added to the <see cref="DirectorySecurity"/> object, modifying the directory's ACL 
        ///    to include the full control rights for the current user.
        /// 5. Finally, the updated <see cref="DirectorySecurity"/> object is applied to the directory using the 
        ///    <see cref="DirectoryInfo.SetAccessControl"/> method. This method updates the directory's access control list, 
        ///    effectively applying the new permissions to the directory. The current user will now have full control over the 
        ///    directory and its contents.
        /// 
        /// <example>
        /// If you have a directory located at "C:\MyDirectory" and you want to ensure that the current user has full control 
        /// over this directory, you can call the method as follows:
        /// <code>
        /// string directoryPath = @"C:\MyDirectory";
        /// SetDirectoryPermissions(directoryPath);
        /// </code>
        /// After calling this method, the specified directory will have its permissions updated to grant the current user full 
        /// control, allowing them to manage the directory contents freely. If the directory doesn't already exist, it will be created.
        /// </example>
        /// </remarks>
        /// <exception cref="UnauthorizedAccessException">
        /// Thrown if the current user does not have permission to change the directory's security settings.
        /// </exception>
        /// <exception cref="ArgumentException">
        /// Thrown if the provided <paramref name="path"/> is invalid or refers to a non-existent directory.
        /// </exception>
        private static void SetDirectoryPermissions(string path)
        {
            // Step 1: Create a DirectoryInfo object for the directory at the specified path
            // This allows us to interact with the directory, retrieve its security settings, and make changes to those settings.
            DirectoryInfo di = new DirectoryInfo(path);

            // Step 2: Retrieve the current access control list (ACL) for the directory
            // This is achieved using the GetAccessControl() method, which returns a DirectorySecurity object representing the current ACL.
            DirectorySecurity security = di.GetAccessControl();

            // Step 3: Create a new FileSystemAccessRule for the current user
            // We are granting FullControl rights to the current user identified by Environment.UserName.
            // The FileSystemRights.FullControl enum value allows the user to perform any operation on the directory, including 
            // reading, writing, modifying, and deleting files or subdirectories.
            // The AccessControlType.Allow specifies that this rule should allow the user to perform the granted operations.
            security.AddAccessRule(new FileSystemAccessRule(
                Environment.UserName,                   // The user for whom to grant the permissions. This uses the current user's name.
                FileSystemRights.FullControl,           // Full control rights over the directory and its contents.
                AccessControlType.Allow));              // Allow the specified rights to be granted.

            // Step 4: Apply the updated ACL to the directory
            // The SetAccessControl method is used to apply the updated DirectorySecurity object back to the directory.
            // This updates the directory's permissions, ensuring that the current user has the granted full control over the directory.
            di.SetAccessControl(security);

            // Additional Considerations:
            // 1. The method does not perform checks to see if the directory exists. If the directory doesn't exist at the provided path,
            //    an exception will be thrown. You may want to call Directory.Exists(path) before invoking this method to check
            //    whether the directory exists or not. If it doesn't exist, you could create it first using Directory.CreateDirectory(path).
            // 2. If the current user does not have permission to modify the access control list, an UnauthorizedAccessException 
            //    will be thrown. To handle this case, you can add error handling to gracefully inform the user or log the exception.
            // 3. The method assumes that the directory exists and that the user has access to modify the directory’s permissions.
        }
        /// <summary>
        /// This method attempts to read a JSON file from the provided path, deserialize its content into a list of `EnvHoujiyouModel` objects, and return that list.
        /// If any error occurs during the reading or deserialization process, or if the file doesn't exist, it will return an empty list. 
        /// The method also ensures that the directory containing the file exists before attempting to read it.
        /// </summary>
        /// <param name="file">The full path to the JSON file to be read, containing data in JSON format to be deserialized into `EnvHoujiyouModel` objects.</param>
        /// <returns>
        /// This method returns a list of `EnvHoujiyouModel` objects that were deserialized from the provided JSON file. If the file does not exist, 
        /// or an error occurs during the reading or deserialization process, it returns an empty list.
        /// </returns>
        /// <remarks>
        /// This method performs the following steps:
        /// 
        /// 1. **Ensuring the directory exists:**
        ///    Before attempting to read from the file, the method extracts the directory part of the file path using `Path.GetDirectoryName(file)`. 
        ///    It then calls the `EnsureDirectoryExists` method to ensure that the directory exists. 
        ///    If the directory does not exist, the method will create it and apply appropriate permissions.
        ///    
        ///    This ensures that the directory is in place before attempting to read the file, thus preventing issues that might occur if the directory is missing.
        ///
        /// 2. **Checking if the file exists:**
        ///    The method then checks whether the specified file exists at the provided path using the `File.Exists(file)` function. 
        ///    If the file exists, the method proceeds to read the file content. If the file is not found, it returns an empty list directly. 
        ///    This check is necessary to avoid errors that could occur when attempting to read a non-existing file.
        ///
        /// 3. **Reading the file content:**
        ///    If the file exists, the method opens the file and reads its content using a `StreamReader` with `UTF-8` encoding. 
        ///    The `StreamReader` is wrapped in a `using` statement, ensuring that the resources are properly disposed of after reading the file content. 
        ///    The entire content of the file is read into the `jsonContent` string variable. This is necessary because the file content needs to be read as a single string before deserialization.
        ///    
        ///    The use of `UTF-8` encoding ensures that the method can handle various text formats, including those with special characters or non-ASCII text.
        ///
        /// 4. **Deserializing the JSON content:**
        ///    After reading the file, the method proceeds to deserialize the content of the `jsonContent` string into a list of `EnvHoujiyouModel` objects. 
        ///    This is done using the `JsonConvert.DeserializeObject<List<EnvHoujiyouModel>>(jsonContent)` method from the `Newtonsoft.Json` library. 
        ///    If the JSON is valid and matches the expected structure, this operation will convert the JSON string into a list of `EnvHoujiyouModel` instances. 
        ///    If the JSON content is null, malformed, or doesn't match the expected structure, the method will return an empty list instead. 
        ///    This ensures the method can handle malformed JSON gracefully without throwing exceptions.
        ///    
        ///    Returning an empty list in case of a deserialization failure ensures that the calling code will not crash or receive null values unexpectedly, which would complicate error handling.
        ///    
        /// 5. **Error handling:**
        ///    The entire process of reading the file and deserializing its content is wrapped in a `try-catch` block. This is done to handle any exceptions that may occur, such as:
        ///    - **File reading issues** (e.g., file being in use, access denied, file corruption).
        ///    - **Deserialization issues** (e.g., invalid JSON format, unexpected content).
        ///    - **General exceptions** (e.g., permission issues, file path problems).
        ///    
        ///    If any exceptions are thrown during the process, they are caught in the `catch` block, where the error message is logged to the console using `Console.WriteLine($"Error reading JSON: {ex.Message}")`.
        ///    This logging helps developers quickly identify what went wrong and where, without having to rely on external error monitoring or complex debugging tools. 
        ///    The method will then return an empty list, ensuring that the program continues running without throwing exceptions or breaking the flow of execution. 
        ///    This approach is particularly useful in scenarios where the file may not always be available, or where the data is not guaranteed to be in the correct format.
        ///    
        ///    Logging the error message is an essential part of debugging and improving the system, and it provides valuable information for troubleshooting.
        ///    
        /// 6. **Returning an empty list by default:**
        ///    If the file does not exist, or if an error occurs during reading or deserialization, the method returns a default empty list (`new List<EnvHoujiyouModel>()`).
        ///    This prevents the caller from receiving `null` and simplifies error handling in the calling code, as it will always receive a valid list object, whether it contains data or not.
        ///    Returning an empty list instead of `null` also simplifies scenarios where the method is used as part of a larger collection of operations, as there is no need to check for `null` before proceeding.
        /// </remarks>
        /// <exception cref="Exception">
        ///    The method does not throw any exceptions explicitly. However, any exceptions that occur during the file reading or deserialization process are caught internally and logged to the console.
        ///    The method will always return a list, even in the case of an error, preventing crashes and maintaining the application flow.
        /// </exception>
        public static List<EnvHoujiyouModel> GetColorsFromJson(string file)
        {
            try
            {
                // Step 1: Ensure that the directory containing the JSON file exists.
                // This will create the directory if it doesn't exist and set proper permissions.
                string settingPath = Path.GetDirectoryName(file);
                EnsureDirectoryExists(settingPath); // This ensures that the directory is available before reading the file.

                // Step 2: Check if the file exists before attempting to read it.
                // This prevents errors related to reading a non-existing file.
                if (File.Exists(file))
                {
                    // Step 3: If the file exists, read its content into a string variable.
                    string jsonContent;
                    using (var reader = new StreamReader(file, Encoding.UTF8))
                    {
                        // Read all content of the file as a UTF-8 string.
                        jsonContent = reader.ReadToEnd();
                    }

                    // Step 4: Deserialize the JSON string into a list of EnvHoujiyouModel objects.
                    // This converts the raw JSON into actual objects we can work with in the application.
                    // If deserialization fails or results in null, return an empty list.
                    return JsonConvert.DeserializeObject<List<EnvHoujiyouModel>>(jsonContent) ?? new List<EnvHoujiyouModel>();
                }

                // Step 5: If the file does not exist, return an empty list.
                return new List<EnvHoujiyouModel>();
            }
            catch (Exception ex)
            {
                // Step 6: Log the error if any exception occurs during the process.
                Console.WriteLine($"Error reading JSON: {ex.Message}");

                // Step 7: In case of any error, return an empty list to prevent application crashes.
                return new List<EnvHoujiyouModel>();
            }
        }
        /// <summary>
        /// This method generates a new unique identifier based on the current date and time. The identifier is derived from the system's current 
        /// date and time in the format "yyyyMMddHHmmssfff", which includes the year, month, day, hour, minute, second, and millisecond.
        /// This ensures that the ID is unique and can be used for scenarios where unique, time-based identifiers are required.
        /// The generated ID is returned as a `long` (64-bit signed integer), which is capable of holding the large number that results from 
        /// concatenating the date and time components.
        /// </summary>
        /// <returns>
        /// This method returns a `long` value representing the current date and time, formatted as "yyyyMMddHHmmssfff". The returned value 
        /// will be a large number that is unique at the time it is generated, down to the millisecond.
        /// </returns>
        /// <remarks>
        /// The method works as follows:
        /// 
        /// 1. **Retrieving the Current Date and Time:**
        ///    The method uses `DateTime.Now`, which provides the current local date and time based on the system's clock. This is important 
        ///    because the returned identifier will be based on the exact time when the method is called. The `DateTime.Now` object contains 
        ///    detailed information, such as the current year, month, day, hour, minute, second, and millisecond, which are necessary for 
        ///    generating a unique ID.
        /// 
        /// 2. **Formatting the Date and Time:**
        ///    The method calls `ToString("yyyyMMddHHmmssfff")` on the `DateTime.Now` object. This formats the current date and time into a 
        ///    string of the following format:
        ///    - **yyyy**: Four digits for the year (e.g., 2025)
        ///    - **MMdd**: Two digits each for the month and day (e.g., 03 for March, 25 for the 25th)
        ///    - **HH**: Two digits for the hour (24-hour format, e.g., 14 for 2:00 PM)
        ///    - **mm**: Two digits for the minute
        ///    - **ss**: Two digits for the second
        ///    - **fff**: Three digits for the millisecond
        ///    
        ///    This precise format ensures that the generated ID reflects the exact moment of creation, down to the millisecond. For example, 
        ///    if the method is called at "2025-03-25 14:30:15.123", the generated ID would be `20250325143015123`.
        /// 
        /// 3. **Converting to a Long:**
        ///    Once the date and time are formatted as a string, the method uses `long.Parse()` to convert the string into a `long` (64-bit signed integer). 
        ///    This conversion is necessary because the ID needs to be returned as a numeric value that can be stored, compared, or used as a key 
        ///    in a database. A `long` type is chosen to handle the potentially large number produced by the concatenation of all the date/time 
        ///    components.
        ///    
        ///    The use of `long.Parse()` ensures that the string is parsed correctly into a number, and any invalid format would result in an exception, 
        ///    although such an error is unlikely given that the format is based strictly on numeric digits.
        ///    
        /// 4. **Uniqueness and Precision:**
        ///    The generated ID is highly precise and unique because it is based on the exact time of generation, down to the millisecond. This ensures 
        ///    that calls to `GenerateNewId` made within the same day, hour, minute, second, and millisecond will generate different values. However, 
        ///    there is still a possibility that two calls within the exact same millisecond (if the system clock is precisely synchronized) could generate 
        ///    the same ID. This method is best suited for use cases where this level of granularity is sufficient (e.g., logging, identifiers for temporary items).
        /// 
        /// 5. **Use Cases:**
        ///    - **Generating Unique IDs for Temporary Data:** This method is useful in scenarios where unique identifiers are required for objects, such 
        ///      as temporary data entries, session identifiers, or log entry keys.
        ///    - **Unique Keys for Database Records:** The method can also be employed to generate unique keys for database records, assuming the 
        ///      granularity of the time-based ID is sufficient for the application (i.e., IDs are unlikely to conflict).
        ///    - **Time-based Identifiers:** For scenarios where it's important to generate an ID that reflects the exact time an event occurred, 
        ///      this method can be leveraged effectively.
        /// 
        /// 6. **Potential Improvements:**
        ///    - **Thread Safety:** Although this method is simple and works well in most cases, it is important to ensure thread safety if multiple threads 
        ///      are calling this method simultaneously. In some cases, the same millisecond might be shared by multiple threads, potentially leading to 
        ///      non-unique IDs. To mitigate this, you could append a random or incrementing value to the ID, ensuring uniqueness even in multithreaded environments.
        ///    - **Validation of `long.Parse`:** Currently, the method does not validate whether the formatted string can always be converted to a `long`. 
        ///      For very large systems with high precision needs, additional safeguards could be implemented, such as checking if the formatted string 
        ///      exceeds the `long` limit before attempting to parse.
        /// </remarks>
        /// <exception cref="FormatException">
        ///    The method could throw a `FormatException` if the formatted string does not meet the expected numeric format or is in some other 
        ///    way invalid for conversion to a `long`. This is extremely unlikely, but it's a consideration if the time format were to change in the future.
        /// </exception>
        public static long GenerateNewId()
        {
            // Retrieve the current date and time and format it into a string in the "yyyyMMddHHmmssfff" format
            // which includes the year, month, day, hour, minute, second, and millisecond for uniqueness.
            return long.Parse(DateTime.Now.ToString("yyyyMMddHHmmssfff"));
        }
    }
    /// <summary>
    /// The `ColorToBrushConverter` is a custom implementation of the `IValueConverter` interface, which is typically used in data-binding scenarios 
    /// in WPF (Windows Presentation Foundation) applications. This class is designed to convert a string representation of a color code 
    /// (such as a hex code or named color) into a corresponding `SolidColorBrush`. A `SolidColorBrush` is commonly used in WPF to define 
    /// colors that can be applied to various UI elements, such as backgrounds, borders, and text.
    /// 
    /// <para>
    /// The `ColorToBrushConverter` works specifically for the case where a color code (in string format) is bound to a property in XAML, 
    /// and it needs to be converted into a brush so that it can be used to set the color of a UI element. The class implements the `IValueConverter` 
    /// interface, which contains two methods: `Convert` and `ConvertBack`. This converter performs the conversion from a color code string to 
    /// a `SolidColorBrush` when binding data to UI elements.
    /// </para>
    /// 
    /// <para>
    /// The `Convert` method attempts to convert the provided `value` (a color code string) into a `SolidColorBrush` using the `BrushConverter` 
    /// class. If the provided string is not a valid color code, the method returns `Brushes.Transparent` as the default fallback color. 
    /// This ensures that the UI element will still have a brush applied even if the color code is invalid.
    /// </para>
    /// 
    /// <para>
    /// The `ConvertBack` method is not implemented in this class because this converter is intended to be used in one-way data binding scenarios. 
    /// A one-way binding means that the color is converted from a model property (a string representing a color code) to a UI element property 
    /// (a `SolidColorBrush`). Since there is no need to convert back from a `SolidColorBrush` to a string color code, this method throws a `NotImplementedException`.
    /// </para>
    /// 
    /// <para>
    /// This converter is particularly useful when you have dynamic color codes being set via user input, configuration files, or other sources, 
    /// and you want to automatically apply the color to a WPF element. Instead of manually creating a `SolidColorBrush` object and handling errors 
    /// for invalid color codes, the `ColorToBrushConverter` streamlines the process by abstracting away the conversion logic.
    /// </para>
    /// 
    /// <para>
    /// Key Features:
    /// <list type="bullet">
    ///   <item>Converts string-based color codes (e.g., hex codes, named colors) to `SolidColorBrush` objects for use in WPF bindings.</item>
    ///   <item>Handles invalid color codes gracefully by returning a default value (`Brushes.Transparent`) in case of an error.</item>
    ///   <item>Provides a reusable solution that can be applied to multiple UI elements through data binding in XAML, reducing code duplication.</item>
    ///   <item>Does not implement the `ConvertBack` method as it is intended for one-way data binding scenarios.</item>
    ///   <item>Can be easily extended to support more complex color conversion logic if necessary (e.g., parsing color codes with alpha transparency).</item>
    /// </list>
    /// </para>
    /// </summary>
    public class ColorToBrushConverter : IValueConverter
    {
        /// <summary>
        /// Converts a color code string to a `SolidColorBrush`. 
        /// This method is called during data binding when a color string is bound to a UI element property that expects a `Brush` type.
        /// 
        /// <para>
        /// The method first checks if the provided `value` is a string (the expected type). If the `value` is a valid string representing a 
        /// color code (such as a hex code or named color), it tries to convert the string into a `SolidColorBrush` using the `BrushConverter` class.
        /// If the conversion is successful, it returns the `SolidColorBrush`. 
        /// If the string does not represent a valid color (e.g., an invalid hex code), it catches the exception and returns `Brushes.Transparent` 
        /// as a fallback, ensuring that the UI element has a valid color (or lack thereof) even when the color code is invalid.
        /// </para>
        /// 
        /// <para>
        /// Example:
        /// If the bound value is "#FF5733" (a hex color code), this method will return a `SolidColorBrush` with that color.
        /// If the bound value is "InvalidColor", the method will return `Brushes.Transparent`.
        /// </para>
        /// </summary>
        /// <param name="value">The color code string to be converted to a `SolidColorBrush`.</param>
        /// <param name="targetType">The target type for the conversion. In this case, it is expected to be `SolidColorBrush`.</param>
        /// <param name="parameter">An optional parameter that can be used to modify the conversion logic (not used in this case).</param>
        /// <param name="culture">The culture information for formatting. This is not used in this case but is included for compatibility with localization.</param>
        /// <returns>A `SolidColorBrush` corresponding to the provided color code, or `Brushes.Transparent` if the color code is invalid.</returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the input value is a valid string
            if (value is string colorCode)
            {
                try
                {
                    // Try to convert the color string to a SolidColorBrush using BrushConverter
                    return (SolidColorBrush)new BrushConverter().ConvertFromString(colorCode);
                }
                catch
                {
                    // If the conversion fails (e.g., invalid color code), return Brushes.Transparent as a fallback
                    return Brushes.Transparent;
                }
            }

            // If the value is not a valid string, return Brushes.Transparent
            return Brushes.Transparent;
        }

        /// <summary>
        /// Converts a `SolidColorBrush` back to a color string. 
        /// This method is not implemented as this converter is intended for one-way data binding (i.e., converting color codes to brushes).
        /// </summary>
        /// <param name="value">The brush to be converted back to a color code string (not used in this implementation).</param>
        /// <param name="targetType">The target type for the conversion (not used in this implementation).</param>
        /// <param name="parameter">An optional parameter (not used in this implementation).</param>
        /// <param name="culture">The culture information for formatting (not used in this implementation).</param>
        /// <returns>Throws a NotImplementedException, as this method is not needed for one-way bindings.</returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Not implemented as the converter is intended for one-way data binding only.
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The `StringToBrushConverter` class implements the `IValueConverter` interface, which is typically used in data-binding scenarios
    /// in WPF (Windows Presentation Foundation) applications. This class is designed to convert a string representing a color (such as
    /// a color name, hex code, or RGB string) into a corresponding `SolidColorBrush`. The `SolidColorBrush` is a commonly used object
    /// in WPF that can be applied to various UI elements such as backgrounds, borders, and text.
    ///
    /// <para>
    /// This converter is useful when a color value, represented as a string (for example, `"#FF5733"`, `"Red"`, or `"rgb(255, 87, 51)"`),
    /// is bound to a WPF element property that expects a `Brush` type. The converter will automatically convert the color string into 
    /// a `SolidColorBrush` that can be used in the UI elements.
    /// </para>
    /// 
    /// <para>
    /// The `Convert` method takes a color string as input, checks whether the string is valid and not empty, and then attempts to 
    /// convert it into a `SolidColorBrush` using the `BrushConverter` class. If the input string is empty, null, or whitespace, 
    /// the method returns `Brushes.Transparent`, which is a fallback transparent brush.
    /// </para>
    /// 
    /// <para>
    /// The `ConvertBack` method is not implemented in this class, as this converter is intended for one-way data binding only. 
    /// This means that the color code is bound to a UI property (such as background color), but there is no need to convert 
    /// back from a brush to a string color code.
    /// </para>
    ///
    /// <para>
    /// Key Features:
    /// <list type="bullet">
    ///   <item>Converts a color string (e.g., hex code, named color) to a `SolidColorBrush` for use in WPF data binding.</item>
    ///   <item>Handles cases where the input string is invalid (null, empty, or whitespace) by returning `Brushes.Transparent`.</item>
    ///   <item>Provides a simple and reusable solution for binding string-based color codes to WPF UI elements in XAML.</item>
    ///   <item>Does not implement the `ConvertBack` method as it is designed for one-way binding from string to brush.</item>
    /// </list>
    /// </para>
    /// </summary>
    public class StringToBrushConverter : IValueConverter
    {
        /// <summary>
        /// Converts a color string to a `SolidColorBrush`. 
        /// This method is called during data binding when a color string (e.g., hex code or named color) is bound to a UI element 
        /// property that expects a `Brush` type.
        /// 
        /// <para>
        /// The method first checks if the input `value` is a valid non-null and non-whitespace string. If the string is valid, 
        /// it attempts to convert it into a `SolidColorBrush` using the `BrushConverter`. 
        /// If the conversion is successful, the `SolidColorBrush` is returned. 
        /// If the string is empty, null, or whitespace, the method returns `Brushes.Transparent` to ensure the UI element 
        /// still has a valid brush applied, even if the color string is invalid.
        /// </para>
        /// 
        /// <para>
        /// Example:
        /// If the bound value is `"#FF5733"`, the method will return a `SolidColorBrush` with that color.
        /// If the bound value is an empty string or `null`, the method will return `Brushes.Transparent`.
        /// </para>
        /// </summary>
        /// <param name="value">The color string (e.g., hex code, color name) to be converted to a `SolidColorBrush`.</param>
        /// <param name="targetType">The target type for the conversion. In this case, it is expected to be `SolidColorBrush`.</param>
        /// <param name="parameter">An optional parameter that can be used to modify the conversion logic (not used in this case).</param>
        /// <param name="culture">The culture information for formatting. This is not used in this case but is included for compatibility with localization.</param>
        /// <returns>A `SolidColorBrush` corresponding to the provided color string, or `Brushes.Transparent` if the string is invalid.</returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the input value is a valid non-null and non-whitespace string
            if (value is string colorString && !string.IsNullOrWhiteSpace(colorString))
            {
                try
                {
                    // Attempt to convert the string to a SolidColorBrush using the BrushConverter
                    return (SolidColorBrush)new BrushConverter().ConvertFromString(colorString);
                }
                catch
                {
                    // If conversion fails (e.g., invalid color string), return Brushes.Transparent
                    return Brushes.Transparent;
                }
            }

            // If the value is null, empty, or whitespace, return Brushes.Transparent
            return Brushes.Transparent;
        }

        /// <summary>
        /// This method is not implemented because the converter is intended for one-way data binding from a color string to a brush.
        /// Since there is no need to convert from a brush back to a string, the method throws a `NotImplementedException`.
        /// </summary>
        /// <param name="value">The brush to be converted back to a color string (not used in this implementation).</param>
        /// <param name="targetType">The target type for the conversion (not used in this implementation).</param>
        /// <param name="parameter">An optional parameter (not used in this implementation).</param>
        /// <param name="culture">The culture information for formatting (not used in this implementation).</param>
        /// <returns>Throws a `NotImplementedException` as the method is not needed for one-way bindings.</returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Not implemented, as the converter is intended for one-way data binding only
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The `ContentToVisibilityConverter` class implements the `IValueConverter` interface and is used for converting a given content value 
    /// to a corresponding `Visibility` state in WPF applications. This converter is useful in scenarios where the visibility of a UI element 
    /// needs to be toggled based on specific conditions, such as whether the content matches a specified value.
    ///
    /// <para>
    /// In WPF, the `Visibility` property of UI elements can be set to `Visible`, `Collapsed`, or `Hidden` to control their display state.
    /// This converter helps automate the logic to show or hide UI elements based on the content value, making it easier to manage visibility 
    /// directly in XAML data bindings.
    /// </para>
    /// 
    /// <para>
    /// The `Convert` method takes the content value and compares it to the `parameter`. If the content matches the parameter value, 
    /// the method returns `Visibility.Visible`. Otherwise, it returns `Visibility.Collapsed`, which hides the UI element.
    /// If no parameter is provided, the method defaults to returning `Visibility.Collapsed`.
    /// </para>
    /// 
    /// <para>
    /// The `ConvertBack` method is not implemented in this case, as this converter is designed for one-way data binding only. 
    /// This means that it converts from the content value to the visibility state, but there is no need to convert back from visibility 
    /// to content value.
    /// </para>
    ///
    /// <para>
    /// Key Features:
    /// <list type="bullet">
    ///   <item>Converts a content value to a `Visibility` state (`Visible` or `Collapsed`).</item>
    ///   <item>Provides an optional parameter to specify the value that should trigger visibility.</item>
    ///   <item>Defaults to `Collapsed` if no match is found or if no parameter is provided.</item>
    ///   <item>Supports one-way data binding only, as the `ConvertBack` method is not implemented.</item>
    /// </list>
    /// </para>
    /// </summary>
    public class ContentToVisibilityConverter : IValueConverter
    {
        /// <summary>
        /// Converts the content value to a corresponding `Visibility` state. 
        /// This method is used in data binding scenarios where the visibility of a UI element 
        /// should be controlled based on the value of a property.
        /// 
        /// <para>
        /// The method compares the provided `value` to the `parameter`. If the values match, 
        /// the UI element's visibility is set to `Visible`. If the values do not match, or if 
        /// no parameter is provided, the visibility is set to `Collapsed`, effectively hiding 
        /// the element.
        /// </para>
        /// 
        /// <para>
        /// Example:
        /// If the bound value is `"Show"` and the `parameter` is `"Show"`, the element will be visible.
        /// If the bound value is `"Hide"`, it will be collapsed regardless of the parameter value.
        /// </para>
        /// </summary>
        /// <param name="value">The content value (e.g., a string or object) to be compared against the parameter.</param>
        /// <param name="targetType">The target type for the conversion, which should be `Visibility`.</param>
        /// <param name="parameter">The parameter to which the content value is compared. If the value matches, the visibility is set to `Visible`.</param>
        /// <param name="culture">The culture information for formatting, which is not used in this case but is included for compatibility with localization.</param>
        /// <returns>A `Visibility` value: `Visible` if the content matches the parameter, otherwise `Collapsed`.</returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // If no parameter is provided, default to Collapsed to hide the element
            if (parameter == null)
            {
                return Visibility.Collapsed;
            }

            // Check if the content value matches the parameter and return corresponding visibility
            if (value != null && value.ToString() == parameter.ToString())
            {
                return Visibility.Visible;
            }

            // If no match, return Collapsed to hide the element
            return Visibility.Collapsed;
        }

        /// <summary>
        /// This method is not implemented because the converter is intended for one-way data binding. 
        /// The `ConvertBack` method is not needed, as there is no scenario where visibility needs 
        /// to be converted back into content value.
        /// </summary>
        /// <param name="value">The visibility value to be converted back to the content value (not used in this implementation).</param>
        /// <param name="targetType">The target type for the conversion (not used in this implementation).</param>
        /// <param name="parameter">An optional parameter (not used in this implementation).</param>
        /// <param name="culture">The culture information for formatting (not used in this implementation).</param>
        /// <returns>Always throws a `NotImplementedException` because this converter is one-way.</returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Not implemented, as this is a one-way data binding converter
            return null;
        }
    }
    /// <summary>
    /// The `ButtonGroupFilterConverter` is a custom implementation of the `IMultiValueConverter` interface that filters a collection of `EnvHoujiyouModel` objects 
    /// (representing buttons) based on a specified section key. This converter is intended to be used in a WPF application's `MultiBinding` scenario, where multiple 
    /// values (the collection of buttons and a filter group key) are provided, and the converter outputs a filtered collection of buttons.
    /// </summary>
    /// <remarks>
    /// This converter performs the following:
    /// <list type="bullet">
    ///   <item>Validates the input values to ensure that the required parameters are passed.</item>
    ///   <item>Filters the collection of `EnvHoujiyouModel` objects based on the section key provided as a string.</item>
    ///   <item>Logs relevant information for debugging purposes (e.g., the values being passed to the converter and the filtered result).</item>
    /// </list>
    /// </remarks>
    public class ButtonGroupFilterConverter : IMultiValueConverter
    {
        /// <summary>
        /// Converts an array of input values into a filtered collection of buttons based on the section key.
        /// This method is called when binding multiple values to a property (e.g., a list of buttons and a section key).
        /// </summary>
        /// <param name="values">An array of values passed to the converter. The first element should be a collection of buttons, and the second element should be a filter group key.</param>
        /// <param name="targetType">The target type for the conversion result. This is typically the type of the property being bound.</param>
        /// <param name="parameter">An optional parameter that can be passed to the converter.</param>
        /// <param name="culture">The culture information used during the conversion.</param>
        /// <returns>A filtered collection of buttons that match the specified section key, or null if the conversion fails.</returns>
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the number of input values is correct (at least two values)
            if (values.Length < 2)
            {
                // Log a warning if there are insufficient values passed to the converter
                System.Diagnostics.Debug.WriteLine("Insufficient values in the converter.");
                return null;
            }

            // Log the input values for debugging purposes
            System.Diagnostics.Debug.WriteLine($"Values[0] (Buttons): {values[0]}");
            System.Diagnostics.Debug.WriteLine($"Values[1] (SectionKey): {values[1]}");

            // Validate the types of the input values: the first should be a collection of buttons, and the second should be a string (filter group key)
            if (values[0] is IEnumerable<EnvHoujiyouModel> buttons && values[1] is string filterGroup)
            {
                // Filter the buttons collection by matching the section with the filter group key
                var filteredButtons = buttons.Where(button => button.Section == filterGroup).ToList();

                // Log the result of the filtering process for debugging purposes
                System.Diagnostics.Debug.WriteLine($"Filtered Buttons: {filteredButtons.Count}");

                // Return the filtered collection of buttons
                return filteredButtons;
            }

            // Return null if the input values are not in the expected format
            return null;
        }

        /// <summary>
        /// Converts a value back from the target property to the source values. 
        /// In this implementation, this method is not required and will throw a `NotImplementedException` if called.
        /// </summary>
        /// <param name="value">The value to be converted back.</param>
        /// <param name="targetTypes">An array of target types for the conversion result.</param>
        /// <param name="parameter">An optional parameter passed to the converter.</param>
        /// <param name="culture">The culture information used during the conversion.</param>
        /// <returns>Throws a `NotImplementedException` as this converter does not support the ConvertBack operation.</returns>
        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture)
        {
            // ConvertBack is not implemented as this converter is used for one-way conversion (from source to target).
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The `BooleanToVisibilityConverter` is a custom implementation of the `IValueConverter` interface. It is used in WPF applications to convert a boolean 
    /// value (`true` or `false`) into a corresponding `Visibility` value (`Visibility.Visible` or `Visibility.Collapsed`).
    /// </summary>
    /// <remarks>
    /// This converter is often used to show or hide elements in a WPF user interface based on a boolean value. 
    /// The boolean value determines whether the element is visible or collapsed:
    /// <list type="bullet">
    ///   <item>If the boolean value is `true`, the element will be set to `Visibility.Visible`.</item>
    ///   <item>If the boolean value is `false`, the element will be set to `Visibility.Collapsed`.</item>
    /// </list>
    /// This converter is typically used with the `Visibility` property of UI elements in XAML, where a boolean condition controls the visibility of controls.
    /// </remarks>
    public class BooleanToVisibilityConverter : IValueConverter
    {
        /// <summary>
        /// Converts a boolean value to a `Visibility` value.
        /// </summary>
        /// <param name="value">The boolean value that determines the visibility of the element. 
        /// If the value is `true`, the method returns `Visibility.Visible`; otherwise, it returns `Visibility.Collapsed`.</param>
        /// <param name="targetType">The target type of the conversion, which in this case is `Visibility`.</param>
        /// <param name="parameter">An optional parameter that could be used for additional logic, but is not used in this implementation.</param>
        /// <param name="culture">The culture information used during the conversion. This is also not utilized in this case.</param>
        /// <returns>
        /// The `Visibility.Visible` if the boolean value is `true`; otherwise, returns `Visibility.Collapsed`.
        /// </returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // If the value is true, return Visibility.Visible; otherwise, return Visibility.Collapsed
            return value is bool boolValue && boolValue ? Visibility.Visible : Visibility.Collapsed;
        }

        /// <summary>
        /// Converts a `Visibility` value back to a boolean value.
        /// </summary>
        /// <remarks>
        /// This method is not implemented because we are not converting back from `Visibility` to a boolean value.
        /// The `ConvertBack` method is not required in this scenario as the visibility is a one-way binding.
        /// </remarks>
        /// <param name="value">The value to be converted back (not used in this case).</param>
        /// <param name="targetType">The target type of the conversion (not used in this case).</param>
        /// <param name="parameter">An optional parameter (not used in this case).</param>
        /// <param name="culture">The culture information (not used in this case).</param>
        /// <returns>Throws a `NotImplementedException` because we are not converting from `Visibility` to boolean.</returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // The ConvertBack method is not implemented since this converter is for one-way conversion
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The `ButtonExtensions` class provides attached properties for customizing the appearance of `Button` elements in a WPF application. 
    /// These attached properties allow developers to adjust the transparency of a button's background, font, and border as well as to define 
    /// the type of line used for the button's border (e.g., solid, dashed). By using these attached properties, UI elements can be styled dynamically 
    /// through XAML, offering a clean and consistent way to control the button's visual aspects.
    ///
    /// <para>
    /// This class provides the following attached properties:
    /// <list type="bullet">
    ///   <item><b>Transparency</b>: Controls the transparency of the button's background.</item>
    ///   <item><b>FontTransparency</b>: Controls the transparency of the button's font color.</item>
    ///   <item><b>BorderTransparency</b>: Controls the transparency of the button's border.</item>
    ///   <item><b>LineType</b>: Defines the type of border line (e.g., solid, dashed) for the button's border.</item>
    /// </list>
    /// </para>
    ///
    /// <para>
    /// Each attached property is registered using `DependencyProperty.RegisterAttached`, which makes it possible to bind these properties 
    /// in XAML and modify them at runtime. The attached properties ensure that developers can apply these customizations to any `UIElement`, 
    /// particularly `Button` elements, without needing to subclass or extend the button itself.
    /// </para>
    ///
    /// <para>
    /// Key Features:
    /// <list type="bullet">
    ///   <item>Provides attached properties for easy customization of button appearance.</item>
    ///   <item>Supports dynamic control of transparency for background, font, and border.</item>
    ///   <item>Enables customization of border line type (solid, dashed, etc.).</item>
    ///   <item>All properties use default values, such as fully opaque transparency and solid border lines, to ensure safe default behavior.</item>
    /// </list>
    /// </para>
    /// </summary>
    public static class ButtonExtensions
    {
        /// <summary>
        /// The attached property for controlling the transparency of the button's background.
        /// The default value is 1.0, which represents full opacity (no transparency).
        /// This property can be used to make the button background more or less transparent.
        /// </summary>
        public static readonly DependencyProperty TransparencyProperty =
            DependencyProperty.RegisterAttached(
                "Transparency", // Name of the attached property
                typeof(double), // The type of the property (double for transparency value)
                typeof(ButtonExtensions), // Owner type of the attached property (ButtonExtensions class)
                new PropertyMetadata(1.0)); // Default value (fully opaque)

        /// <summary>
        /// Gets the transparency value of the button's background.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) for which the transparency is being retrieved.</param>
        /// <returns>The transparency value as a `double` (range from 0.0 for fully transparent to 1.0 for fully opaque).</returns>
        public static double GetTransparency(UIElement element)
        {
            return (double)element.GetValue(TransparencyProperty);
        }

        /// <summary>
        /// Sets the transparency value for the button's background.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) to which the transparency will be applied.</param>
        /// <param name="value">The transparency value to set (range from 0.0 to 1.0).</param>
        public static void SetTransparency(UIElement element, double value)
        {
            element.SetValue(TransparencyProperty, value);
        }

        /// <summary>
        /// The attached property for controlling the transparency of the button's font.
        /// The default value is 1.0, which represents full opacity (no transparency).
        /// This property can be used to make the button text more or less transparent.
        /// </summary>
        public static readonly DependencyProperty FontTransparencyProperty =
            DependencyProperty.RegisterAttached(
                "FontTransparency", // Name of the attached property
                typeof(double), // The type of the property (double for transparency value)
                typeof(ButtonExtensions), // Owner type of the attached property (ButtonExtensions class)
                new PropertyMetadata(1.0)); // Default value (fully opaque)

        /// <summary>
        /// Gets the transparency value of the button's font.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) for which the font transparency is being retrieved.</param>
        /// <returns>The font transparency value as a `double` (range from 0.0 for fully transparent to 1.0 for fully opaque).</returns>
        public static double GetFontTransparency(UIElement element)
        {
            return (double)element.GetValue(FontTransparencyProperty);
        }

        /// <summary>
        /// Sets the transparency value for the button's font.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) to which the font transparency will be applied.</param>
        /// <param name="value">The font transparency value to set (range from 0.0 to 1.0).</param>
        public static void SetFontTransparency(UIElement element, double value)
        {
            element.SetValue(FontTransparencyProperty, value);
        }

        /// <summary>
        /// The attached property for controlling the transparency of the button's border.
        /// The default value is 1.0, which represents full opacity (no transparency).
        /// This property can be used to make the button's border more or less transparent.
        /// </summary>
        public static readonly DependencyProperty BorderTransparencyProperty =
            DependencyProperty.RegisterAttached(
                "BorderTransparency", // Name of the attached property
                typeof(double), // The type of the property (double for transparency value)
                typeof(ButtonExtensions), // Owner type of the attached property (ButtonExtensions class)
                new PropertyMetadata(1.0)); // Default value (fully opaque)

        /// <summary>
        /// Gets the transparency value of the button's border.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) for which the border transparency is being retrieved.</param>
        /// <returns>The border transparency value as a `double` (range from 0.0 for fully transparent to 1.0 for fully opaque).</returns>
        public static double GetBorderTransparency(UIElement element)
        {
            return (double)element.GetValue(BorderTransparencyProperty);
        }

        /// <summary>
        /// Sets the transparency value for the button's border.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) to which the border transparency will be applied.</param>
        /// <param name="value">The border transparency value to set (range from 0.0 to 1.0).</param>
        public static void SetBorderTransparency(UIElement element, double value)
        {
            element.SetValue(BorderTransparencyProperty, value);
        }

        /// <summary>
        /// The attached property for controlling the type of border line used on the button.
        /// The default value is "SolidLine", meaning the border will have a solid line.
        /// This property can be used to change the border line type (e.g., dashed, dotted).
        /// </summary>
        public static readonly DependencyProperty LineType =
            DependencyProperty.RegisterAttached(
                "LineType", // Name of the attached property
                typeof(string), // The type of the property (string for line type)
                typeof(ButtonExtensions), // Owner type of the attached property (ButtonExtensions class)
                new PropertyMetadata("SolidLine")); // Default value ("SolidLine")

        /// <summary>
        /// Gets the type of line for the button's border.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) for which the line type is being retrieved.</param>
        /// <returns>The line type as a `string` (e.g., "SolidLine", "DashedLine", "DottedLine").</returns>
        public static string GetLineType(UIElement element)
        {
            return (string)element.GetValue(LineType);
        }

        /// <summary>
        /// Sets the type of line for the button's border.
        /// </summary>
        /// <param name="element">The `UIElement` (usually a `Button`) to which the line type will be applied.</param>
        /// <param name="value">The line type value to set (e.g., "SolidLine", "DashedLine", "DottedLine").</param>
        public static void SetLineType(UIElement element, string value)
        {
            element.SetValue(LineType, value);
        }
    }
    /// <summary>
    /// The `StringToDoubleConverter` is a custom implementation of the `IValueConverter` interface. It is used in WPF applications to convert between 
    /// a string and a double value. This converter provides two-way data binding between string and double properties, allowing for seamless 
    /// conversion from one type to another in the user interface (UI).
    /// </summary>
    /// <remarks>
    /// This converter is useful when you need to bind a `double` property to a UI element (e.g., a TextBox) where the value is represented as a string, 
    /// and vice versa. It handles the following conversions:
    /// <list type="bullet">
    ///   <item>Converts a `double` value to its string representation.</item>
    ///   <item>Converts a string value back to a `double`, and if the string cannot be parsed to a valid `double`, it returns `DependencyProperty.UnsetValue`.</item>
    /// </list>
    /// This converter is typically used in WPF applications where two-way data binding between numeric values (e.g., `double`) and text-based UI elements 
    /// (e.g., `TextBox`) is needed.
    /// </remarks>
    public class StringToDoubleConverter : IValueConverter
    {
        /// <summary>
        /// Converts a `double` value to its string representation.
        /// </summary>
        /// <param name="value">The `double` value to convert. If the value is `null`, it returns an empty string.</param>
        /// <param name="targetType">The target type of the conversion, which in this case is `string`.</param>
        /// <param name="parameter">An optional parameter that could be used for additional logic, but is not used in this implementation.</param>
        /// <param name="culture">The culture information used during the conversion. This is also not utilized in this case.</param>
        /// <returns>The string representation of the `double` value, or an empty string if the value is `null`.</returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Convert the double value to string. If the value is null, return an empty string.
            return value?.ToString() ?? string.Empty;
        }

        /// <summary>
        /// Converts a string value back to a `double`.
        /// </summary>
        /// <param name="value">The string value to be converted. If the string can be parsed as a valid `double`, it returns the `double` value; otherwise, it returns `DependencyProperty.UnsetValue`.</param>
        /// <param name="targetType">The target type of the conversion, which in this case is `double`.</param>
        /// <param name="parameter">An optional parameter (not used in this case).</param>
        /// <param name="culture">The culture information used during the conversion (not used in this case).</param>
        /// <returns>
        /// A `double` value if the string can be successfully parsed; otherwise, `DependencyProperty.UnsetValue`.
        /// </returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Try to parse the string value to a double. If successful, return the result, otherwise return UnsetValue.
            if (double.TryParse(value?.ToString(), out var result))
            {
                return result;
            }
            // Return UnsetValue if parsing fails
            return DependencyProperty.UnsetValue;
        }
    }
    /// <summary>
    /// The `TextBoxHelper` class is a utility class that provides a static helper method to handle `TextChanged` events for `TextBox` elements in a WPF application.
    /// It allows for validating user input and provides feedback to the user by changing the appearance of the `TextBox`. If the input is valid, it updates the associated data source.
    /// This is particularly useful when working with data-bound controls such as `DataGrid` where input needs to be validated before any data updates occur.
    /// </summary>
    /// <remarks>
    /// This helper class is designed to simplify the process of handling text input validation and updating associated data sources. It is useful when you need to validate data entered 
    /// by the user in real time, such as numbers, formulas, or any other structured data. By providing instant visual feedback (highlighting the `TextBox` in red for invalid input), 
    /// it improves the user experience and ensures that invalid data is not saved or processed. 
    /// The class provides a mechanism to trigger updates to the bound data source (such as a `DataGrid`'s data collection) only when valid input is entered, ensuring that only
    /// correct data is propagated to the rest of the application.
    /// </remarks>
    public static class TextBoxHelper
    {
        /// <summary>
        /// Handles the `TextChanged` event for a `TextBox` by validating the input and updating the associated data source if the input is valid.
        /// This method provides real-time feedback to the user by changing the background and foreground colors of the `TextBox`. If the input is valid, it triggers a data update 
        /// via the provided `updateAction`. Otherwise, it highlights the `TextBox` with a red color indicating an invalid input.
        /// </summary>
        /// <typeparam name="T">The type of the model associated with the data source (e.g., a model class bound to a `DataGrid`). This allows flexibility in handling different types of collections.</typeparam>
        /// <param name="textBox">The `TextBox` control whose text is being modified by the user. It is the UI element that triggers the validation process.</param>
        /// <param name="itemsSource">The collection bound to the `DataGrid` or other data-bound UI element that may need to be updated based on the user’s input. This is typically a list or observable collection of items.</param>
        /// <param name="updateAction">An action delegate that allows for the data source to be updated with the modified input. It could be saving the data to a file, updating a database, or refreshing a UI element.</param>
        /// <remarks>
        /// This method validates the input of the `TextBox` when the user types something into it. It checks whether the input matches a valid number or formula using 
        /// `ObjectsHelper.IsValidFormulaOrNumber` (a utility function likely designed to ensure that the input follows a specific format). If the input is valid:
        /// - It resets the appearance of the `TextBox` to its default state (no error highlighting).
        /// - If a valid `itemsSource` is provided, it calls the `updateAction` to trigger any data updates based on the input.
        /// If the input is invalid:
        /// - It highlights the `TextBox` background with a light pink color, indicating an error.
        /// - It sets the foreground color to red, making the invalid input highly visible to the user.
        /// </remarks>
        public static void HandleTextChanged<T>(TextBox textBox, IEnumerable<T> itemsSource, Action<IEnumerable<T>> updateAction)
        {
            // Early exit if the textBox is null to avoid null reference exceptions. 
            // This helps prevent unnecessary processing if there is no valid TextBox to operate on.
            if (textBox == null) return;

            // Trim the input text to remove any leading or trailing spaces. This ensures that accidental spaces do not cause invalid input or validation errors.
            string inputText = textBox.Text.Trim();

            // Validate the trimmed input text. In this case, `IsValidFormulaOrNumber` checks whether the input is a valid formula or a numerical value.
            // This is important because you may want to accept only specific data formats (e.g., formulas or numbers), and this validation ensures that incorrect formats 
            // are flagged immediately.
            if (ObjectsHelper.IsValidFormulaOrNumber(inputText))
            {
                // If the input is valid, we clear any previous background or foreground color changes.
                // This ensures that if the user corrects an earlier invalid input, the `TextBox` appearance will be reset to normal.
                textBox.ClearValue(TextBox.BackgroundProperty);  // Clears any custom background color applied previously.
                textBox.ClearValue(TextBox.ForegroundProperty);  // Clears any custom foreground color applied previously.

                // If the `itemsSource` is not null (i.e., there is a bound collection to update), 
                // invoke the provided `updateAction`. This allows the application to react to valid input and 
                // propagate the changes to the data source, such as saving the modified data to a file or updating a view model.
                if (itemsSource != null)
                {
                    // The `updateAction` delegate is invoked, passing the `itemsSource` collection. This allows external logic to handle 
                    // how the data source should be updated based on the valid input entered by the user.
                    // For example, this could trigger saving the data to a database or refreshing the UI.
                    updateAction?.Invoke(itemsSource);  // Safe invocation using null-conditional operator to ensure `updateAction` is not null.
                }
            }
            else
            {
                // If the input is invalid, we change the `TextBox`'s appearance to give the user clear feedback.
                // The light pink background and red foreground text help to visually indicate that the input was invalid and needs correction.
                textBox.Background = System.Windows.Media.Brushes.LightPink;  // Set the background color to light pink to signal an error.
                textBox.Foreground = System.Windows.Media.Brushes.Red;  // Set the foreground color to red to make the invalid input more noticeable.

                // This provides instant feedback to the user, so they know that they need to correct their input immediately. 
                // This is useful in situations where incorrect input could cause errors downstream (e.g., incorrect data being saved or processed).
            }
        }
    }
    /// <summary>
    /// The <c>TemplateHelper</c> class provides a collection of utility methods designed to create 
    /// and apply various styles and templates dynamically within a WPF application. 
    /// This class focuses on the generation of DataTemplates and Styles to be used 
    /// in UI elements such as <see cref="TextBox"/>, <see cref="ComboBox"/>, and <see cref="TextBlock"/>, 
    /// enabling a consistent and reusable approach to styling and behavior configuration.
    /// 
    /// The primary purpose of this class is to encapsulate the logic required for generating 
    /// dynamic UI components without the need for extensive XAML definitions. 
    /// By defining these templates and styles in code, it allows for greater flexibility 
    /// in modifying UI elements at runtime while maintaining a centralized structure for 
    /// managing styling and behavior.
    /// 
    /// Key functionalities of the <c>TemplateHelper</c> class include:
    /// 
    /// - **Creating Cell Templates**: 
    ///   Generates templates for displaying data-bound text elements, ensuring proper styling
    ///   and binding configurations. This is particularly useful in <see cref="System.Windows.Controls.DataGrid"/>
    ///   or similar controls that require dynamic column generation.
    /// 
    /// - **Creating Editing Templates**: 
    ///   Constructs DataTemplates that define editable fields, such as text boxes, ensuring
    ///   proper two-way binding and content alignment. The generated templates can also
    ///   incorporate special behavior such as event handling for input validation.
    /// 
    /// - **Creating Styles for Alignment and Content Formatting**: 
    ///   Defines styles for aligning content in various UI elements, ensuring that
    ///   <see cref="TextBlock"/> and <see cref="TextBox"/> components have consistent 
    ///   vertical and horizontal alignment.
    /// 
    /// - **Handling ComboBox Styling and Behavior**: 
    ///   Provides methods to style ComboBox elements dynamically, including setting up 
    ///   event handlers, applying consistent alignment, and defining item selection behaviors.
    /// 
    /// - **Supporting Custom Event Handling**: 
    ///   Includes event handler setup methods, such as handling key press events for 
    ///   validation within input fields, particularly when working with localization 
    ///   requirements where certain values are restricted.
    /// 
    /// ## Use Cases:
    /// 
    /// The <c>TemplateHelper</c> class is particularly useful in scenarios where:
    /// - The UI needs to be dynamically generated at runtime, such as when constructing
    ///   a DataGrid with varying columns based on user preferences.
    /// - Centralized styling is required to maintain consistency across multiple views
    ///   and controls without repeating XAML style definitions.
    /// - Event-driven validation and input handling are needed, particularly for forms
    ///   that require localized or restricted input.
    /// 
    /// ## Example Usage:
    /// 
    /// ```csharp
    /// DataTemplate cellTemplate = TemplateHelper.CreateCellTemplate("PropertyName");
    /// DataTemplate editingTemplate = TemplateHelper.CreateEditingTemplate("EditableProperty");
    /// Style centeredStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));
    /// ```
    /// 
    /// By using the <c>TemplateHelper</c> class, developers can improve maintainability,
    /// reduce redundant XAML code, and enhance the flexibility of their WPF applications.
    /// </summary>
    public static class TemplateHelper
    {
        /// <summary>
        /// Creates a `Style` with centered alignment for either a `TextBlock` or `TextBox` based on the target type passed as a parameter.
        /// The `Style` for `TextBlock` will set both `VerticalAlignment` and `HorizontalAlignment` to `Center`, ensuring that the text is centered both horizontally and vertically within the `TextBlock`.
        /// Similarly, for `TextBox`, the content inside the `TextBox` will be centered by setting both `VerticalContentAlignment` and `HorizontalContentAlignment` properties to `Center`.
        /// </summary>
        /// <param name="targetType">The type of the element for which to create the centered style. This should be either `TextBlock` or `TextBox`.</param>
        /// <returns>A `Style` object containing the alignment settings for either a `TextBlock` or `TextBox`, depending on the passed `targetType`.</returns>
        /// <remarks>
        /// The `Style` is created dynamically based on the `targetType`. If the `targetType` is `TextBlock`, the method creates a style for `TextBlock` that centers the content.
        /// If the `targetType` is `TextBox`, the method creates a style for `TextBox` that centers the content inside the `TextBox` using `VerticalContentAlignment` and `HorizontalContentAlignment`.
        /// 
        /// This is a common requirement when creating a user interface where controls need to display content in a visually pleasing and centered way. Rather than manually setting the
        /// alignment properties on each control, this method allows the centralized application of these styles, making your code cleaner and more maintainable.
        /// 
        /// The use of `Style` in WPF allows developers to define property values (like alignment) that can be reused across different instances of the same control.
        /// This helps in keeping the UI consistent without having to repeat style definitions.
        /// </remarks>
        public static Style CreateCenteredStyle(Type targetType)
        {
            // Check if the provided targetType is `TextBlock`. If so, we create a style that will center the content of the `TextBlock`.
            // The `TextBlock` will have both its vertical and horizontal alignment set to `Center`.
            if (targetType == typeof(TextBlock))
            {
                return new Style(typeof(TextBlock))
                {
                    // Set the vertical alignment of the `TextBlock` to `Center` so that the text is vertically centered.
                    // This means the text will be placed in the middle of the `TextBlock`, no matter how much space is available.
                    Setters =
                {
                    new Setter(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center),
                    // Set the horizontal alignment of the `TextBlock` to `Center`, which ensures that the text is also centered horizontally within the available width.
                    // This is particularly useful if the `TextBlock` is in a container with more space than the text itself.
                    new Setter(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center)
                }
                };
            }

            // If the targetType is not `TextBlock`, it must be `TextBox`, so we create a style for `TextBox` instead.
            return new Style(typeof(TextBox))
            {
                Setters =
            {
                // Set the vertical content alignment of the `TextBox` to `Center` so that the content (like text or placeholders) is vertically centered inside the `TextBox`.
                // This ensures that the content is placed evenly within the height of the `TextBox`, which is particularly useful when the height of the `TextBox` is more than the content itself.
                new Setter(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center),
                // Set the horizontal content alignment of the `TextBox` to `Center` so that the content inside the `TextBox` is horizontally aligned in the middle.
                // This is important to ensure that the text is always placed in the center of the `TextBox`, regardless of its width.
                new Setter(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center)
            }
            };
        }
        // This static variable holds the value for a ComboBox, and it is initially set to `null`, indicating no selection or default value has been set.
        // It can be used across different parts of the application to store or manipulate the selected value from a ComboBox, possibly within other functions or methods.
        // Though not directly used in this method, it may serve other purposes in your application such as tracking the selected value across various views or pages.
        public static string comboBoxValue = null;
        #region ComboBoxOnEditStyle
        /// <summary>
        /// This method creates a custom `Style` for the `ComboBox` control, which is used for editing elements within a `ComboBox`. 
        /// The style applies several customizations to the `ComboBox`, including setting a custom event handler for the `SelectionChanged` event,
        /// adjusting content alignment, and styling the `ComboBoxItem` elements. This method encapsulates these customizations into a reusable `Style` object.
        /// </summary>
        /// <param name="selectionChangedEventHandler">The `SelectionChangedEventHandler` that will be applied to the `ComboBox`'s `SelectionChanged` event. 
        /// This event handler is responsible for handling changes to the selected item in the `ComboBox`.</param>
        /// <returns>A `Style` object configured for a `ComboBox`, which includes customized event handling, content alignment, and item styling.</returns>
        /// <remarks>
        /// The `ComboBox` is a common WPF control used for displaying a list of items from which the user can select. This helper method provides a convenient way to apply custom styling
        /// to the `ComboBox` and ensure consistency in its behavior and appearance across the application. The customizations provided by this style make the `ComboBox` more user-friendly
        /// and ensure that it fits with the desired design of the application. The style is applied to the `ComboBox` to handle the `SelectionChanged` event, align the content appropriately,
        /// and ensure that the `ComboBoxItem` elements are styled consistently.
        /// </remarks>
        public static Style CreateComboBoxEditingElementStyle(SelectionChangedEventHandler selectionChangedEventHandler)
        {
            // Initialize a new Style object for the ComboBox control. The style will be applied to all ComboBox elements in the context where it's used.
            // The target type of this style is ComboBox, meaning that it will define properties specifically for ComboBox controls.
            var style = new Style(typeof(ComboBox));

            // Set the event handler for the SelectionChanged event. The SelectionChanged event is triggered whenever the user selects a new item in the ComboBox.
            // This event handler is responsible for handling the logic that occurs after the user changes the selected item in the ComboBox.
            // The provided event handler will be executed when the event is fired, allowing the application to react to user selections.
            SetSelectionChangedEventHandler(style, selectionChangedEventHandler);

            // Set content alignment properties. These properties control the positioning of the content within the ComboBox.
            // The method SetContentAlignment(style) will configure the ComboBox to center the text or other content both horizontally and vertically.
            // This helps to ensure that the content inside the ComboBox is consistently aligned, regardless of the size of the ComboBox or the content inside it.
            SetContentAlignment(style);

            // Style the ComboBox item container (ComboBoxItem). This step customizes the appearance of the individual items within the ComboBox.
            // By default, ComboBox items might have a standard appearance that does not fit with the overall design of the application.
            // SetComboBoxItemStyle(style) ensures that all ComboBox items are styled consistently according to the application's requirements.
            SetComboBoxItemStyle(style);

            // Return the fully configured Style object. The returned style can be applied to a ComboBox in XAML or programmatically, 
            // ensuring that the ComboBox has the desired behavior (custom SelectionChanged handler) and appearance (content alignment and item styling).
            return style;
        }
        /// <summary>
        /// This private helper method sets the `SelectionChanged` event handler for a given `ComboBox` style.
        /// It attaches the provided `SelectionChangedEventHandler` to the `SelectionChanged` event of the `ComboBox` control.
        /// </summary>
        /// <param name="comboBoxStyle">The `Style` object applied to the `ComboBox` control. This style will be modified to include the event handler.</param>
        /// <param name="selectionChangedEventHandler">The event handler method that will be invoked when the `SelectionChanged` event occurs on the `ComboBox`.</param>
        /// <remarks>
        /// The `SelectionChanged` event is fired when the user changes the selected item in the `ComboBox`. By setting this event handler through the style,
        /// we ensure that the event handler is automatically applied whenever the `ComboBox` is used, thus centralizing the customization of event handling.
        /// This is useful when you want to apply the same behavior across multiple `ComboBox` controls in the application, rather than having to attach
        /// the event handler to each individual `ComboBox` programmatically. It enhances code reusability and keeps the UI logic clean and maintainable.
        /// </remarks>
        private static void SetSelectionChangedEventHandler(Style comboBoxStyle, SelectionChangedEventHandler selectionChangedEventHandler)
        {
            // Add the event handler to the style's Setters collection using an EventSetter.
            // EventSetter is a way to specify event handlers in XAML styles.
            // The ComboBox.SelectionChangedEvent is the event we are attaching the handler to.
            // When this event is triggered (i.e., when the user changes the selected item in the ComboBox),
            // the provided selectionChangedEventHandler will be executed.
            comboBoxStyle.Setters.Add(new EventSetter(ComboBox.SelectionChangedEvent, selectionChangedEventHandler));
        }
        /// <summary>
        /// This private helper method sets the content alignment properties for the `ComboBox` style.
        /// It configures both the horizontal and vertical alignment of the content inside the `ComboBox` to be centered.
        /// </summary>
        /// <param name="comboBoxStyle">The `Style` object applied to the `ComboBox` control. This style will be modified to include the alignment properties.</param>
        /// <remarks>
        /// By setting the content alignment properties in the style, we ensure that the content inside all `ComboBox` controls that use this style is
        /// consistently centered both horizontally and vertically. This is especially useful in scenarios where the default alignment may not provide
        /// the desired appearance, and you want a uniform, aesthetically pleasing layout across all ComboBoxes.
        /// These settings allow the content inside the ComboBox (like text or items) to be centered, giving a polished and well-aligned look to the UI.
        /// </remarks>
        private static void SetContentAlignment(Style comboBoxStyle)
        {
            // Add a Setter to center the content horizontally within the ComboBox.
            // This ensures that the content inside the ComboBox, such as the selected item or the text in the drop-down,
            // is horizontally aligned to the center of the ComboBox control.
            comboBoxStyle.Setters.Add(new Setter(ComboBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center));

            // Add a Setter to center the content vertically within the ComboBox.
            // This ensures that the content inside the ComboBox is vertically aligned to the center of the ComboBox control,
            // providing a balanced and aesthetically pleasing appearance regardless of the height of the ComboBox.
            comboBoxStyle.Setters.Add(new Setter(ComboBox.VerticalContentAlignmentProperty, VerticalAlignment.Center));
        }
        /// <summary>
        /// This private helper method sets the style for the `ComboBoxItem` elements in the `ComboBox`.
        /// It customizes the background and foreground of the `ComboBoxItem`, and adds triggers to handle the `Selected` and `MouseOver` states.
        /// </summary>
        /// <param name="comboBoxStyle">The `Style` object applied to the `ComboBox` control. This style will be modified to include a customized `ItemContainerStyle` for the `ComboBoxItem` elements.</param>
        /// <remarks>
        /// The method customizes the appearance of each `ComboBoxItem` inside the `ComboBox`. This allows us to have full control over how each item
        /// in the list is displayed, including setting the background and foreground colors, and adding interactivity with mouse-over and selection states.
        /// By applying this style to the `ItemContainerStyle` property, the customizations are automatically applied to every `ComboBoxItem` inside the ComboBox.
        /// This is a great way to enhance the user experience by making the items visually appealing and interactive.
        /// </remarks>
        private static void SetComboBoxItemStyle(Style comboBoxStyle)
        {
            // Create a new Style specifically for ComboBoxItem elements inside the ComboBox.
            var comboBoxItemStyle = new Style(typeof(ComboBoxItem));

            // Set the default background color for the ComboBoxItem.
            // This ensures that every ComboBoxItem has a light blue background color by default.
            comboBoxItemStyle.Setters.Add(new Setter(ComboBoxItem.BackgroundProperty, Brushes.LightBlue));

            // Set the default foreground color for the ComboBoxItem.
            // The foreground color determines the text color inside each ComboBoxItem. In this case, it's set to black.
            comboBoxItemStyle.Setters.Add(new Setter(ComboBoxItem.ForegroundProperty, Brushes.Black));

            // Add a trigger to handle the "Selected" state of the ComboBoxItem.
            // This trigger will allow the ComboBoxItem to have a different visual appearance when it is selected.
            comboBoxItemStyle.Triggers.Add(CreateComboBoxItemSelectedTrigger());

            // Add a trigger to handle the "MouseOver" state of the ComboBoxItem.
            // This trigger will allow the ComboBoxItem to change its appearance when the user hovers the mouse over it.
            comboBoxItemStyle.Triggers.Add(CreateComboBoxItemMouseOverTrigger());

            // Apply the custom ComboBoxItem style to the ComboBox by setting the ItemContainerStyle property.
            // This means that the styling defined here will be applied to all ComboBoxItem elements inside the ComboBox.
            comboBoxStyle.Setters.Add(new Setter(ComboBox.ItemContainerStyleProperty, comboBoxItemStyle));
        }
        /// <summary>
        /// Creates a `DataTrigger` specifically designed for `ComboBoxItem` that triggers whenever the item is selected.
        /// The `DataTrigger` is based on the `IsSelected` property of the `ComboBoxItem`. When an item is selected, this trigger
        /// alters the appearance of the item by changing the background color to a darker shade (`DarkBlue`) and the text color 
        /// (foreground) to white (`White`). This helps users visually identify the selected item in a ComboBox. 
        /// </summary>
        /// <returns>
        /// Returns a `DataTrigger` that is activated when the `IsSelected` property of a `ComboBoxItem` is set to `true` (i.e., 
        /// the item is selected). Upon activation, the `DataTrigger` applies styling changes to the `ComboBoxItem`, changing its 
        /// background and foreground colors.
        /// </returns>
        /// <remarks>
        /// The `DataTrigger` is a powerful tool in WPF (Windows Presentation Foundation) that enables changes in style based on
        /// a particular condition or state of a UI element. In this case, the condition is the `IsSelected` property of a
        /// `ComboBoxItem`, which determines whether or not the item is currently selected by the user. The use of this trigger
        /// enhances the user interface by providing a clear visual cue to indicate which item is currently selected in a ComboBox. 
        /// By altering the colors of the item when selected, it increases user interaction clarity, which is essential in UI/UX design. 
        /// 
        /// This method, when invoked, returns a `DataTrigger` that is specifically tailored for the visual styling of a selected
        /// item in a ComboBox. The styling changes are made through the `Setters` property of the `DataTrigger`, which allows
        /// for specific UI properties (like `Background` and `Foreground`) to be modified when the trigger condition is met.
        /// The trigger checks the value of the `IsSelected` property, and when it evaluates to `true`, it applies the defined
        /// setters to modify the appearance of the `ComboBoxItem` accordingly.
        /// </remarks>
        private static DataTrigger CreateComboBoxItemSelectedTrigger()
        {
            // Create a new DataTrigger object. This is used to define a style change that will be triggered by a condition.
            // In this case, the condition is when the ComboBoxItem is selected (i.e., when IsSelected is true).
            return new DataTrigger
            {
                // The Binding property connects the DataTrigger to a specific property of the ComboBoxItem that determines when 
                // the trigger should be activated. In this case, the binding is to the `IsSelected` property of the ComboBoxItem.
                // We use `new Binding("IsSelected")` to target this property directly.
                // The `Source` is set to a new instance of `ComboBoxItem()`, which is the element we are monitoring for changes.
                Binding = new Binding("IsSelected") { Source = new ComboBoxItem() },

                // The Value property is set to true, meaning the trigger will activate when the `IsSelected` property of the
                // `ComboBoxItem` is true, indicating that the item has been selected by the user.
                Value = true,

                // The Setters property is a collection of actions that will be performed when the trigger is activated.
                // These actions define what happens when the item is selected (i.e., when `IsSelected == true`).
                Setters =
                {
                    // The first Setter modifies the Background color of the ComboBoxItem.
                    // When the item is selected, its background color is changed to `DarkBlue`. This gives the user a clear
                    // visual cue that this item is the currently selected one.
                    new Setter(ComboBoxItem.BackgroundProperty, Brushes.DarkBlue),

                    // The second Setter changes the Foreground (text color) of the ComboBoxItem.
                    // When the item is selected, the text color is changed to `White`. This provides contrast against the dark
                    // blue background, making the text more readable and easier to see.
                    new Setter(ComboBoxItem.ForegroundProperty, Brushes.White)
                }
            };
        }
        /// <summary>
        /// Creates a `Trigger` for a `ComboBoxItem` that changes the item's appearance when the mouse hovers over it.
        /// This trigger is based on the `IsMouseOver` property of the `ComboBoxItem`, which indicates whether the mouse
        /// pointer is currently over the item. When the mouse hovers over the item, the trigger modifies the background
        /// color to `LightGray` and the foreground color (text color) to `Black`. This provides a visual cue for the user 
        /// to know that the item is interactive and ready to be selected.
        /// </summary>
        /// <returns>
        /// Returns a `Trigger` that activates when the mouse pointer hovers over a `ComboBoxItem`. Upon activation, it 
        /// modifies the background and foreground colors of the item to provide feedback to the user about the item's 
        /// interactive state. The background changes to `LightGray`, and the foreground (text) changes to `Black`, making
        /// the item visually distinct while hovered over.
        /// </returns>
        /// <remarks>
        /// This method makes use of the `Trigger` class in WPF, which is a powerful feature that allows for automatic
        /// styling changes based on the state of a property. In this case, the trigger is tied to the `IsMouseOver` property
        /// of a `ComboBoxItem`, which tracks whether the mouse cursor is positioned over the item in the ComboBox.
        /// 
        /// The trigger checks if `IsMouseOver` is set to `true`, meaning the mouse is currently hovering over the item. 
        /// When the trigger condition is met, it activates the `Setters`, which apply visual changes to the item. These 
        /// changes help give users feedback that the item is being interacted with, improving the overall user experience.
        /// 
        /// Specifically, the `Setters` modify the `Background` and `Foreground` properties of the `ComboBoxItem`:
        /// - The `Background` property is set to `LightGray`, a color often used to indicate hover or focus states.
        /// - The `Foreground` property is set to `Black` to ensure that the text remains readable and contrasts well against
        ///   the light background.
        /// 
        /// The resulting effect is that when the user hovers their mouse over a `ComboBoxItem`, the item visually responds 
        /// by changing its appearance, making it clear that it is an interactive element.
        /// </remarks>
        private static Trigger CreateComboBoxItemMouseOverTrigger()
        {
            // Create a new Trigger object. A Trigger is used in WPF to define how an element's appearance changes when a 
            // specific condition is met. In this case, the condition is when the mouse hovers over the ComboBoxItem.
            return new Trigger
            {
                // The Property that the Trigger is observing is the `IsMouseOver` property of the ComboBoxItem.
                // This property tracks whether or not the mouse is hovering over the `ComboBoxItem`.
                Property = ComboBoxItem.IsMouseOverProperty,

                // The trigger activates when the `IsMouseOver` property is set to `true`, meaning the mouse pointer
                // is currently hovering over the item.
                Value = true,

                // The Setters property defines what visual changes should occur when the trigger condition is met.
                // In this case, we are setting the background color to `LightGray` and the foreground (text) color to `Black`.
                Setters =
                {
                    // The first Setter changes the Background color of the ComboBoxItem to `LightGray`.
                    // This is commonly used to highlight an item when it is being hovered over, signaling to the user that
                    // the item is interactive and ready to be selected.
                    new Setter(ComboBoxItem.BackgroundProperty, Brushes.LightGray),

                    // The second Setter changes the Foreground color of the ComboBoxItem to `Black`.
                    // The text color (foreground) is set to `Black` to ensure that the text is readable against the light
                    // gray background and provides enough contrast for clarity.
                    new Setter(ComboBoxItem.ForegroundProperty, Brushes.Black)
                }
            };
        }
        #endregion
        /// <summary>
        /// Creates a `DataTemplate` that binds a property to the `TextBlock` element and applies the appropriate styles
        /// based on the provided parameters. The `DataTemplate` will use a `TextBlock` to display data with customizable
        /// text alignment and foreground styles, allowing for dynamic visual representation within data-bound controls
        /// such as `DataGrid` or `ListBox`.
        /// </summary>
        /// <param name="bindingProperty">
        /// The name of the property from the data context to which the `TextBlock` will bind. This property will be displayed
        /// within the `TextBlock` element when the data template is used.
        /// </param>
        /// <param name="specialBindingProperty">
        /// A flag indicating whether the `TextBlock` should use a combined style, consisting of both a centered alignment style
        /// and the additional foreground style. If set to `true`, the `TextBlock` will be styled with both the alignment
        /// and the foreground styles, otherwise, only the alignment style is applied.
        /// </param>
        /// <param name="resources">
        /// A `ResourceDictionary` that provides styles for text alignment (`centeredTextStyle`) and text foreground
        /// (`foregroundTextStyle`). These styles are applied to the `TextBlock` to determine its appearance.
        /// </param>
        /// <returns>
        /// Returns a `DataTemplate` containing a `TextBlock` that is bound to the specified property and styled according to
        /// the provided styles. The `DataTemplate` can be used to define the layout of data-bound controls in a XAML UI, 
        /// enabling dynamic presentation of data with customized styles.
        /// </returns>
        /// <remarks>
        /// This method uses a `FrameworkElementFactory` to programmatically create a `TextBlock` within the `DataTemplate`.
        /// The `TextBlock` is bound to the specified property using the `Binding` class, which supports one-way binding
        /// by default. Additionally, the method allows dynamic style customization by retrieving styles from the `ResourceDictionary`.
        /// If the `specialBindingProperty` flag is set to `true`, it combines the alignment style (`centeredTextStyle`) with
        /// the foreground style (`foregroundTextStyle`) to provide more complex visual feedback based on the data context.
        /// </remarks>
        public static DataTemplate CreateCellTemplate(string bindingProperty, bool specialBindingProperty = false, ResourceDictionary resources = null)
        {
            // Create a new DataTemplate of type TextBlock. The DataTemplate defines the layout and behavior of the data-bound control.
            var dataTemplate = new DataTemplate(typeof(TextBlock));

            // Create a new FrameworkElementFactory for a TextBlock, which will be the visual element used in the DataTemplate.
            var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));

            // Bind the TextBlock's Text property to the specified bindingProperty. This ensures that the TextBlock will
            // display the value of the specified property from the data context when used within a DataGrid or other control.
            textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding(bindingProperty) { Mode = BindingMode.OneWay });

            // Retrieve the "centeredTextStyle" and "foregroundTextStyle" from the provided ResourceDictionary. These styles
            // define the visual appearance of the TextBlock, including text alignment and foreground colors.
            var centerStyle = (Style)resources["centeredTextStyle"];
            var foregroundStyle = (Style)resources["foregroundTextStyle"];

            // Create a new combined style for the TextBlock, starting with the centeredTextStyle as the base style.
            var combinedStyle = new Style(typeof(TextBlock), centerStyle);

            // Add all the setters from the foregroundStyle to the combinedStyle, ensuring that the TextBlock's appearance
            // is updated with the additional foreground styling.
            foreach (var setter in foregroundStyle.Setters)
            {
                combinedStyle.Setters.Add(setter);
            }

            // Add all the triggers from the foregroundStyle to the combinedStyle. Triggers are used to define how the 
            // appearance of the TextBlock should change based on certain conditions (e.g., mouse-over, selected state).
            foreach (var trigger in foregroundStyle.Triggers)
            {
                combinedStyle.Triggers.Add(trigger);
            }

            // Apply the base centered style to the TextBlock created by the FrameworkElementFactory.
            // This ensures that the TextBlock is centered both vertically and horizontally by default.
            textBlockFactory.SetValue(TextBlock.StyleProperty, centerStyle);

            // Check if the specialBindingProperty flag is true, and if so, apply the combined style (which includes both
            // the alignment and foreground styles) to the TextBlock. If the flag is false, only the alignment style is used.
            if (specialBindingProperty)
            {
                textBlockFactory.SetValue(TextBlock.StyleProperty, combinedStyle);
            }

            // Finally, set the visual tree of the DataTemplate to the FrameworkElementFactory. This effectively defines
            // what the content of the DataTemplate will look like when it is used in a UI control.
            dataTemplate.VisualTree = textBlockFactory;

            // Return the created DataTemplate, which can now be used to display data within a DataGrid or other data-bound control.
            return dataTemplate;
        }
        /// <summary>
        /// Creates a DataTemplate containing a TextBox with two-way data binding, allowing users to edit values.
        /// This template is typically used in a DataGrid or other UI elements where text input is required.
        /// It ensures proper content alignment and optionally handles localization by associating a list of localized strings.
        /// If localized strings are provided, a shared KeyUp event handler is added to process user input dynamically.
        /// </summary>
        /// <param name="bindingProperty">
        /// The name of the property in the data model that this TextBox should bind to.
        /// The binding allows the TextBox to reflect and update changes made in the underlying data model.
        /// </param>
        /// <param name="localizedStrings">
        /// An optional list of localized strings that may be used for UI localization.
        /// If provided, these strings will be stored in the TextBox’s Tag property for reference.
        /// The KeyUp event handler will use these localized values to modify the TextBox content dynamically.
        /// </param>
        /// <returns>
        /// A DataTemplate that contains a TextBox with two-way binding to the specified property.
        /// If localizedStrings is provided, an event handler is attached to allow dynamic behavior based on localization settings.
        /// </returns>
        public static DataTemplate CreateEditingTemplate(string bindingProperty, List<string> localizedStrings = null)
        {
            // Create a new DataTemplate. A DataTemplate is used to define the visual structure of a UI element
            // that will be generated dynamically in a UI control such as a DataGrid or ListView.
            // In this case, we are creating a template for a TextBox, which will allow users to input and edit text.
            var dataTemplate = new DataTemplate(typeof(TextBox));

            // The FrameworkElementFactory is used to create UI elements dynamically in a DataTemplate.
            // Here, we are defining a factory that will generate TextBox elements at runtime.
            var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));

            // Set up data binding for the TextBox’s Text property.
            // The binding ensures that the text displayed in the TextBox is linked to a specific property in the data model.
            // The Mode is set to TwoWay, meaning that:
            // - If the value in the data model changes, the TextBox will update to reflect the new value.
            // - If the user types in the TextBox, the underlying data model will be updated with the new input.
            textBoxFactory.SetBinding(TextBox.TextProperty, new Binding(bindingProperty) { Mode = BindingMode.TwoWay });

            // Align the text vertically in the center of the TextBox.
            // This ensures that the text appears properly aligned and does not stick to the top or bottom of the input field.
            textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);

            // Align the text horizontally in the center of the TextBox.
            // This provides a consistent look and makes the text easier to read in table-like structures.
            textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);

            // If a list of localized strings is provided, we will attach additional functionality to the TextBox.
            // Localization is useful when an application supports multiple languages or requires keyword-based text replacements.
            if (localizedStrings != null && localizedStrings.Any())
            {
                // Store the localized string list in the Tag property of the TextBox.
                // The Tag property is a general-purpose storage property that allows us to associate arbitrary data with a UI element.
                // In this case, we store the localized strings so that they can be accessed later in the KeyUp event handler.
                textBoxFactory.SetValue(FrameworkElement.TagProperty, localizedStrings);

                // Attach a KeyUp event handler to the TextBox.
                // The KeyUp event is triggered whenever the user releases a key after pressing it.
                // The purpose of attaching this handler is to enable additional processing of user input, such as:
                // - Automatically replacing certain words with localized versions.
                // - Applying validation rules based on localized content.
                // - Enhancing user experience by dynamically modifying text as it is typed.
                textBoxFactory.AddHandler(TextBox.KeyUpEvent, new System.Windows.Input.KeyEventHandler(SharedTextBox_KeyUp));
            }

            // Assign the constructed FrameworkElementFactory (which contains the TextBox) to the DataTemplate.
            // This step finalizes the DataTemplate and makes it ready for use in UI components such as DataGrids.
            dataTemplate.VisualTree = textBoxFactory;

            // Return the fully constructed DataTemplate.
            // When applied to a UI element, this template will generate a fully functional TextBox 
            // that is bound to the specified property, centered, and optionally enhanced with localization support.
            return dataTemplate;
        }
        /// <summary>
        /// Handles the KeyUp event for TextBox elements used in the dynamically generated DataTemplate.
        /// This method checks if the TextBox contains a value that matches a predefined list of localized strings.
        /// If a match is found, the input is reset to "0" and a warning message is displayed to inform the user.
        /// </summary>
        /// <param name="sender">
        /// The object that triggered the event. This is expected to be a TextBox.
        /// </param>
        /// <param name="e">
        /// The KeyEventArgs that provides information about the key press event, including which key was released.
        /// </param>
        private static void SharedTextBox_KeyUp(object sender, System.Windows.Input.KeyEventArgs e)
        {
            // Ensure that the sender is a valid TextBox and that it currently has focus.
            // This check prevents handling KeyUp events from other controls that may not be relevant.
            if (sender is TextBox textBox && textBox.IsFocused)
            {
                // Retrieve the list of localized strings from the Tag property of the TextBox.
                // The Tag property is used to store additional metadata about the control.
                // In this case, it stores a list of predefined strings that will be used for comparison.
                var localizedStrings = textBox.Tag as List<string>;

                // Ensure that the localizedStrings list is not null and contains at least one item.
                // This prevents unnecessary processing when no localized strings are available.
                if (localizedStrings != null && localizedStrings.Any())
                {
                    // Iterate through each localized string in the list.
                    // The purpose of this loop is to check if any string in the list matches the current ComboBox value.
                    foreach (var localizedString in localizedStrings)
                    {
                        // Compare the current localized string with the value stored in comboBoxValue.
                        // If a match is found, it means the user has entered an invalid input based on localization rules.
                        if (localizedString == comboBoxValue) // Use the comboBox value for comparison
                        {
                            // Reset the TextBox content to "0" to enforce input validation.
                            // This ensures that users cannot enter dimensions or other values when restricted.
                            textBox.Text = "0";

                            // Display a warning message to inform the user that the input is not allowed.
                            // The message includes the matching localized string to provide context for the restriction.
                            // The message box uses a warning icon to visually indicate that the action is not permitted.
                            MessageBox.Show($"{localizedString} です。寸法の入力はできません。",
                                "警告", MessageBoxButton.OK, MessageBoxImage.Warning);

                            // Exit the loop early since we have already found a match and taken the necessary action.
                            break;
                        }
                    }
                }
            }
        }
    }
    public class ThreadSafeObservableCollection<T> : ObservableCollection<T>
    {
        private readonly object _lock = new object();

        public ThreadSafeObservableCollection() : base() { }

        public ThreadSafeObservableCollection(IEnumerable<T> collection) : base(collection) { }

        // Override the methods that modify the collection to ensure thread safety
        public new void Add(T item)
        {
            lock (_lock)
            {
                base.Add(item);
            }
        }

        public new void Clear()
        {
            lock (_lock)
            {
                base.Clear();
            }
        }

        public new bool Remove(T item)
        {
            lock (_lock)
            {
                return base.Remove(item);
            }
        }

        public new void Insert(int index, T item)
        {
            lock (_lock)
            {
                base.Insert(index, item);
            }
        }

        public new void RemoveAt(int index)
        {
            lock (_lock)
            {
                base.RemoveAt(index);
            }
        }

        public new void Move(int oldIndex, int newIndex)
        {
            lock (_lock)
            {
                base.Move(oldIndex, newIndex);
            }
        }
        // Thread-safe Add method
        public void SafeAdd(T item)
        {
            lock (_lock)
            {
                base.Add(item);
            }
        }

        // Thread-safe Remove method
        public bool SafeRemove(T item)
        {
            lock (_lock)
            {
                return base.Remove(item);
            }
        }

        // Thread-safe Clear method
        public void SafeClear()
        {
            lock (_lock)
            {
                base.Clear();
            }
        }

        // Thread-safe Replace method
        public void SafeReplace(IEnumerable<T> items)
        {
            lock (_lock)
            {
                base.Clear();
                foreach (var item in items)
                {
                    base.Add(item);
                }
            }
        }
    }
    public class FileUnlocker
    {
        private const int FILE_DISPOSITION_INFO = 4;

        [DllImport("ntdll.dll", CharSet = CharSet.Unicode)]
        private static extern uint NtSetInformationFile(
            IntPtr fileHandle,
            out uint ioStatusBlock,
            ref FILE_DISPOSITION_INFORMATION fileInformation,
            uint length,
            int fileInformationClass);

        [StructLayout(LayoutKind.Sequential)]
        private struct FILE_DISPOSITION_INFORMATION
        {
            public bool DeleteFile;
        }

        public static void ForceCloseFile(string filePath)
        {
            try
            {
                using (FileStream fs = new FileStream(filePath, FileMode.Open, FileAccess.ReadWrite, FileShare.Delete))
                {
                    FILE_DISPOSITION_INFORMATION info = new FILE_DISPOSITION_INFORMATION
                    {
                        DeleteFile = true
                    };

                    uint ioStatusBlock;
                    uint status = NtSetInformationFile(fs.SafeFileHandle.DangerousGetHandle(), out ioStatusBlock, ref info, (uint)Marshal.SizeOf(info), FILE_DISPOSITION_INFO);

                    if (status != 0)
                    {
                        throw new IOException($"Failed to unlock file with status code: {status}");
                    }
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error force-closing file: {ex.Message}");
            }
        }
    }
    public static class FileHandleUtility
    {
        [DllImport("kernel32.dll")]
        private static extern IntPtr OpenProcess(uint processAccess, bool bInheritHandle, int processId);

        [DllImport("kernel32.dll", SetLastError = true)]
        private static extern bool CloseHandle(IntPtr hObject);

        [DllImport("ntdll.dll", CharSet = CharSet.Auto)]
        private static extern uint NtQuerySystemInformation(
            int SystemInformationClass,
            IntPtr SystemInformation,
            int SystemInformationLength,
            ref int ReturnLength);

        public static void ForceCloseHandles(string filePath)
        {
            var processes = Process.GetProcesses();

            foreach (var process in processes)
            {
                try
                {
                    if (process.HasExited) continue;

                    foreach (ProcessModule module in process.Modules)
                    {
                        if (module.FileName.Contains(filePath))
                        {
                            IntPtr processHandle = OpenProcess(0x001F0FFF, false, process.Id);

                            if (processHandle != IntPtr.Zero)
                            {
                                CloseHandle(processHandle);
                            }
                        }
                    }
                }
                catch
                {
                    // Ignore inaccessible processes
                }
            }
        }
    }
    public class ByteArrayToImageConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value == null || !(value is byte[] byteArray) || byteArray.Length == 0)
                return null;

            try
            {
                using (var memoryStream = new MemoryStream(byteArray))
                {
                    var image = new BitmapImage();
                    image.BeginInit();
                    image.CacheOption = BitmapCacheOption.OnLoad; // Ensures the stream can be closed after loading
                    image.StreamSource = memoryStream;
                    image.EndInit();
                    image.Freeze(); // Make it UI-thread safe
                    return image;
                }
            }
            catch
            {
                return null; // Return null in case of an error to prevent application crashes
            }
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    public class Base64ToImageConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is string base64String)
            {
                return GetImageFromBase64(base64String);
            }
            return null;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return null;
        }

        private BitmapImage GetImageFromBase64(string base64String)
        {
            byte[] imageBytes = System.Convert.FromBase64String(base64String);
            BitmapImage bitmap = new BitmapImage();
            using (MemoryStream stream = new MemoryStream(imageBytes))
            {
                bitmap.BeginInit();
                bitmap.StreamSource = stream;
                bitmap.EndInit();
            }
            return bitmap;
        }
    }
    public class BlobToImageSourceConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the value is of type Blob and not null
            if (value is Blob blob && blob != null)
            {
                // Extract byte array from the Blob
                byte[] byteArray = blob.ToArray();

                // Check if the byte array is not empty
                if (byteArray.Length > 0)
                {
                    try
                    {
                        // Create a MemoryStream from the byte array
                        using (var ms = new MemoryStream(byteArray))
                        {
                            // Ensure that the stream can actually be read
                            if (ms.Length > 0)
                            {
                                var image = new BitmapImage();
                                image.BeginInit();
                                image.StreamSource = ms;
                                image.CacheOption = BitmapCacheOption.OnLoad;
                                image.EndInit();
                                return image;
                            }
                        }
                    }
                    catch (Exception ex)
                    {
                        // Log or handle exceptions if any
                        //Console.WriteLine("Error converting Blob to Image: " + ex.Message);
                    }
                }
            }


            if (value is byte[] byte_Array)
            {
                //Console.WriteLine($"BlobToImageSourceConverter received byte array of size: {byte_Array.Length}");
                try
                {
                    using (var ms = new MemoryStream(byte_Array))
                    {
                        var image = new BitmapImage();
                        image.BeginInit();
                        image.StreamSource = ms;
                        image.CacheOption = BitmapCacheOption.OnLoad;
                        image.EndInit();
                        return image;
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine("Error in BlobToImageSourceConverter: " + ex.Message);
                }
            }
            else
            {
                //Console.WriteLine("BlobToImageSourceConverter received invalid data.");
            }

            // Return a placeholder image in case of an error
            return null;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The <c>EditableToBoolConverter</c> class is a custom value converter that implements 
    /// the <see cref="IValueConverter"/> interface. This converter is used in WPF data binding 
    /// scenarios to convert an editable status value (represented by an integer) into a boolean 
    /// value, which is typically used to enable or disable UI controls such as buttons or textboxes.
    /// 
    /// The <c>EditableToBoolConverter</c> is designed to work with a system where:
    /// - A value of 1 indicates that the control is editable or enabled.
    /// - Any value other than 1 is treated as disabled or non-editable.
    /// 
    /// ## Purpose:
    /// The primary purpose of this converter is to convert an integer value (which could be part 
    /// of a data model or a parameter passed to a binding) into a boolean value, which can then 
    /// be used to control the UI element's state, such as enabling or disabling a button or 
    /// text box in the WPF application.
    /// 
    /// This converter is commonly used for scenarios where:
    /// - The UI should be dynamically updated based on whether certain conditions (represented 
    ///   by an integer flag) are met, such as the availability of data or whether an object 
    ///   is in an editable state.
    /// - It simplifies the XAML code by allowing the logic for converting the integer status 
    ///   into a boolean to be encapsulated within the converter, leaving the binding logic more 
    ///   declarative and clean.
    /// 
    /// ## Benefits:
    /// - **Separation of Concerns**: The conversion logic is abstracted away into the converter, 
    ///   leaving the XAML clean and declarative. It allows UI-related logic to be neatly separated 
    ///   from the business logic.
    /// - **Reusability**: This converter can be reused across the entire application wherever 
    ///   similar conditions (editable or non-editable states) are required, ensuring consistency 
    ///   in behavior.
    /// - **Flexibility**: By using the converter, you can easily modify the behavior later (e.g., 
    ///   change the integer value used for the editable state) without having to alter the 
    ///   data-binding logic throughout the application.
    /// 
    /// ## Example Usage:
    /// You can use this converter in XAML by binding the <see cref="EditableToBoolConverter"/> 
    /// to a UI element's <see cref="UIElement.IsEnabled"/> property, like so:
    /// 
    /// ```xaml
    /// <Window.Resources>
    ///     <local:EditableToBoolConverter x:Key="EditableToBoolConverter" />
    /// </Window.Resources>
    /// 
    /// <Button Content="Submit" IsEnabled="{Binding EditableStatus, Converter={StaticResource EditableToBoolConverter}}" />
    /// ```
    /// 
    /// In this example, if the `EditableStatus` property is 1, the `IsEnabled` property of the 
    /// `Button` will be set to true, thus enabling the button. Otherwise, the button will be 
    /// disabled.
    /// 
    /// ## Conclusion:
    /// The <c>EditableToBoolConverter</c> provides a simple, reusable mechanism for converting 
    /// integer flags into boolean values, improving UI control logic by making it declarative 
    /// and separating concerns between the view and the model.
    /// </summary>
    public class EditableToBoolConverter : IValueConverter
    {
        /// <summary>
        /// Converts the <c>editable</c> integer value (1 or otherwise) into a boolean value.
        /// This method is called during the binding process to transform the data before 
        /// it is displayed or applied to the UI.
        /// 
        /// ## Conversion Logic:
        /// - If the <c>value</c> is an integer and equals 1, the method returns <c>true</c>, 
        ///   indicating that the UI element (such as a button or text box) should be enabled.
        /// - If the <c>value</c> is not 1 (or is any other integer value), it returns <c>false</c>, 
        ///   indicating that the UI element should be disabled.
        /// 
        /// This ensures that UI elements are only enabled when the corresponding editable 
        /// status is true (1).
        /// </summary>
        /// <param name="value">The value passed from the source to the converter. Typically an integer 
        /// representing the editable status of an object.</param>
        /// <param name="targetType">The type of the target property. It is expected to be a boolean 
        /// when binding to properties like <see cref="UIElement.IsEnabled"/>.</param>
        /// <param name="parameter">Optional parameter that may be used to provide additional information 
        /// to the converter. This parameter is not used in this implementation.</param>
        /// <param name="culture">The culture information used during the conversion. It is not needed 
        /// in this case as the conversion is based solely on integer values.</param>
        /// <returns>
        /// Returns <c>true</c> if the editable value is 1, otherwise returns <c>false</c> to disable 
        /// the UI element.
        /// </returns>
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the value is of type int, and if so, check whether it equals 1.
            // If editable == 1, enable the control (return true).
            if (value is int editable)
            {
                return editable == 1; // Enable if editable is 1.
            }

            // Otherwise, disable the control by returning false.
            return false; // Disable otherwise.
        }

        /// <summary>
        /// Converts a boolean value back to its original state. 
        /// This method is not implemented as the conversion is unidirectional in this case.
        /// The intent is to only convert the <see cref="editable"/> integer value into 
        /// a boolean (enabled/disabled) state for UI bindings.
        /// </summary>
        /// <param name="value">The boolean value passed from the target property (e.g., <c>IsEnabled</c>).</param>
        /// <param name="targetType">The target type to which the value should be converted, which is 
        /// expected to be an integer in this case.</param>
        /// <param name="parameter">Optional parameter for conversion. It is not used in this case.</param>
        /// <param name="culture">Culture information used for the conversion, which is not required 
        /// for this case.</param>
        /// <returns>
        /// This method throws a <see cref="NotImplementedException"/> because the conversion 
        /// from boolean back to an integer is not needed in this context.
        /// </returns>
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    public class MultiValueConverter : IMultiValueConverter
    {
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            // Combine values into a single string or object
            return $"{values[0]},{values[1]},{values[2]},{values[3]}";
        }

        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    /// <summary>
    /// The <c>ReloadDataEventArgs</c> class represents event arguments that are passed when a data reload operation occurs. 
    /// This class extends <see cref="System.EventArgs"/> and provides additional information about the 
    /// position of an element or UI component that triggered the reload event.
    /// 
    /// The primary purpose of this class is to store positional data, specifically the 
    /// **left (X-coordinate)** and **top (Y-coordinate)** positions, which can be useful when reloading 
    /// UI elements, repositioning components, or updating visual elements dynamically based on 
    /// their previous positions.
    /// 
    /// ## Key Properties:
    /// - **LeftPosition**: Represents the **horizontal position** (X-axis) of the UI element when the reload event occurs.
    /// - **TopPosition**: Represents the **vertical position** (Y-axis) of the UI element when the reload event occurs.
    /// 
    /// ## Use Cases:
    /// The <c>ReloadDataEventArgs</c> class is particularly useful in scenarios where:
    /// - UI components need to be reloaded while preserving their last known position.
    /// - Dynamic UI updates require positional information to maintain layout consistency.
    /// - Drag-and-drop operations or window repositioning affect UI elements that need to reload their content.
    /// 
    /// ## Example Usage:
    /// 
    /// ```csharp
    /// // Define an event that uses ReloadDataEventArgs
    /// public event EventHandler<ReloadDataEventArgs> DataReloaded;
    /// 
    /// // Raise the event with specific positional values
    /// void ReloadData(double x, double y)
    /// {
    ///     DataReloaded?.Invoke(this, new ReloadDataEventArgs(x, y));
    /// }
    /// 
    /// // Handle the event in a UI component
    /// void OnDataReloaded(object sender, ReloadDataEventArgs e)
    /// {
    ///     Console.WriteLine($"Reloading data at position: Left = {e.LeftPosition}, Top = {e.TopPosition}");
    /// }
    /// ```
    /// 
    /// ## Benefits of Using This Class:
    /// - Ensures that position-based UI reloads remain accurate.
    /// - Encapsulates event-related data in a structured manner.
    /// - Provides a reusable approach for handling positional updates during data refreshes.
    /// 
    /// By utilizing <c>ReloadDataEventArgs</c>, developers can improve UI consistency and provide a smoother 
    /// user experience when reloading or updating UI components.
    /// </summary>
    public class ReloadDataEventArgs : EventArgs
    {
        /// <summary>
        /// Gets the horizontal position (X-coordinate) of the UI element when the reload event occurs.
        /// This value can be used to restore the element's position after reloading its content.
        /// </summary>
        public double LeftPosition { get; }

        /// <summary>
        /// Gets the vertical position (Y-coordinate) of the UI element when the reload event occurs.
        /// This value allows UI components to maintain their placement after a data refresh.
        /// </summary>
        public double TopPosition { get; }

        /// <summary>
        /// Initializes a new instance of the <see cref="ReloadDataEventArgs"/> class with the specified 
        /// left (X-axis) and top (Y-axis) positions.
        /// 
        /// These values represent the position of the UI element that triggered the reload event.
        /// They can be used to ensure that the element retains its previous position after the reload operation.
        /// 
        /// ## Example:
        /// ```csharp
        /// var eventArgs = new ReloadDataEventArgs(100.5, 200.75);
        /// Console.WriteLine($"Reload position: Left = {eventArgs.LeftPosition}, Top = {eventArgs.TopPosition}");
        /// ```
        /// </summary>
        /// <param name="leftPosition">The horizontal position (X-coordinate) of the element.</param>
        /// <param name="topPosition">The vertical position (Y-coordinate) of the element.</param>
        public ReloadDataEventArgs(double leftPosition, double topPosition)
        {
            LeftPosition = leftPosition;
            TopPosition = topPosition;
        }
    }
    /// <summary>
    /// The <c>Extensions</c> class provides a set of useful extension methods for enhancing 
    /// the functionality of existing types without modifying their original definitions.
    /// Extension methods allow adding new behavior to classes and interfaces, improving code 
    /// readability, maintainability, and reducing boilerplate code. The class specifically includes
    /// the <see cref="Let{T}(T, Action{T})"/> method, which is inspired by functional programming 
    /// paradigms and provides a clean and expressive way to handle null checks before performing 
    /// an action on an object.
    /// 
    /// ## Purpose:
    /// - The primary goal of this extension method is to reduce the clutter caused by 
    ///   repetitive null checks in code. Instead of writing explicit null checks before 
    ///   performing operations on an object, this extension allows the operation to execute 
    ///   only when the object is non-null.
    /// 
    /// - By using this method, you can improve code readability and reduce the chance 
    ///   of forgetting null checks, thus enhancing the robustness of your application.
    /// 
    /// ## Benefits:
    /// - **Reduces verbosity**: The method eliminates the need for repetitive null checks, 
    ///   making the code more concise and easier to read.
    /// - **Improves null-safety**: It provides a built-in null check before performing any operation,
    ///   avoiding potential NullReferenceExceptions.
    /// - **Promotes functional programming practices**: This extension promotes a cleaner, more 
    ///   declarative style of programming, which is common in functional languages.
    /// 
    /// ## Example Usage:
    /// 
    /// Here’s an example of how to use the `Let` method:
    /// 
    /// ```csharp
    /// // Let executes the action only if the object is not null.
    /// string message = "Hello, world!";
    /// message.Let(msg => Console.WriteLine(msg)); // Output: "Hello, world!"
    /// 
    /// // Let does nothing if the object is null.
    /// string nullMessage = null;
    /// nullMessage.Let(msg => Console.WriteLine(msg)); // No output, as the object is null
    /// ```
    /// 
    /// ## Conclusion:
    /// The `Let` method is a powerful tool for making code cleaner and more expressive, 
    /// especially when working with nullable objects or optional values.
    /// </summary>
    public static class Extensions
    {
        /// <summary>
        /// The <c>Let</c> extension method executes the provided action on the object, 
        /// but only if the object is not null. This eliminates the need for explicit 
        /// null-checks, making the code more concise and readable.
        /// 
        /// ## Detailed Explanation:
        /// This method is an extension method for any type <c>T</c> and can be used to 
        /// perform an action on an object <c>obj</c> if it is not null. If <c>obj</c> is null, 
        /// the action is not executed, effectively preventing any potential null reference exceptions 
        /// that could occur if the action was attempted on a null object.
        /// 
        /// By using this method, developers can adopt a cleaner, functional-style programming approach, 
        /// reducing the need for verbose null-checking logic. This makes the code more declarative and fluent, 
        /// improving overall readability and reducing the chance of errors due to missed null checks.
        /// 
        /// ## Example Usage:
        /// 
        /// - Case 1: When the object is not null, the action is executed.
        /// ```csharp
        /// string text = "Hello";
        /// text.Let(t => Console.WriteLine(t.ToUpper())); // Output: "HELLO"
        /// ```
        /// - Case 2: When the object is null, the action is not executed, preventing exceptions.
        /// ```csharp
        /// string nullText = null;
        /// nullText.Let(t => Console.WriteLine(t.ToUpper())); // No output, as the object is null
        /// ```
        /// 
        /// ## Why is this method useful?
        /// - **Reduces boilerplate code**: The method eliminates the need for repetitive null checks.
        /// - **Prevents null reference exceptions**: By performing the null check inside the method, 
        ///   it ensures that actions are only executed when the object is valid.
        /// - **Increases code readability**: The method makes it clear that actions should only 
        ///   occur when the object is non-null, enhancing the clarity and maintainability of your code.
        /// 
        /// ## Parameters:
        /// - <c>T obj</c>: The object on which the action will be performed. It can be any type.
        /// - <c>Action<T> action</c>: The action to perform on the object if it is non-null. 
        ///   This action is executed only if the object is not null.
        /// 
        /// </summary>
        /// <typeparam name="T">The type of the object on which the action will be performed.</typeparam>
        /// <param name="obj">The object on which to execute the action.</param>
        /// <param name="action">The action to execute if the object is not null.</param>
        public static void Let<T>(this T obj, Action<T> action)
        {
            // Check if the object is not null before performing the action.
            if (obj != null)
            {
                // Execute the action on the object.
                action(obj);
            }
        }
    }
    public class RelayCommand<T> : ICommand
    {
        private readonly Action<T> _execute;
        private readonly Func<T, bool> _canExecute;

        public RelayCommand(Action<T> execute, Func<T, bool> canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public bool CanExecute(object parameter)
        {
            return _canExecute == null || (parameter is T model && _canExecute(model));
        }

        public void Execute(object parameter)
        {
            if (parameter is T model)
            {
                _execute(model);
            }
            else
            {
                throw new InvalidCastException($"RelayCommand<{typeof(T).Name}>: Unable to cast parameter of type '{parameter?.GetType().Name}' to '{typeof(T).Name}'.");
            }
        }

        // Connect CanExecuteChanged to WPF CommandManager
        public event EventHandler CanExecuteChanged
        {
            add => CommandManager.RequerySuggested += value;
            remove => CommandManager.RequerySuggested -= value;
        }

        // Call this method manually if needed to refresh the UI
        public void RaiseCanExecuteChanged()
        {
            CommandManager.InvalidateRequerySuggested();
        }
    }

    public class LengthMinToReadOnlyConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // ❌ Not editable when value is 0
            // ✅ Editable when value is NOT 0
            if (value is string stringValue && double.TryParse(stringValue, out double doubleValue))
            {
                // If value is "0", return true (read-only), otherwise return false (editable)
                return doubleValue == 0;
            }
            return true;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }
    public class LengthMaxToReadOnlyConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // ❌ Not editable when value is 0
            // ✅ Editable when value is NOT 0
            if (value is string stringValue && double.TryParse(stringValue, out double doubleValue))
            {
                // If value is "0", return true (read-only), otherwise return false (editable)
                return doubleValue == AppDbConfig.MaxBeamLength;
            }
            return true;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }

    public class LengthMaxToVisibilityConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return (value?.ToString() == AppDbConfig.MaxBeamLengthText) ? Visibility.Collapsed : Visibility.Visible;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return Binding.DoNothing;
        }
    }


}

```

## EnvViewModel.cs
```csharp
using Fw.Data;
using Fw.Models;
using System.Collections.ObjectModel;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media.Imaging;
using Newtonsoft.Json;
using System.IO;
using Microsoft.EntityFrameworkCore;
using System.Reflection;
using System.Collections;
using System.Windows.Input;
using Application = System.Windows.Application;
using HorizontalAlignment = System.Windows.HorizontalAlignment;
using TextBox = System.Windows.Controls.TextBox;
using MessageBox = System.Windows.MessageBox;
using System.Linq.Expressions;
namespace Fw.StaticMenu.DynamicMenuItem.ViewModels
{
    public class EnvViewModel<T> : BaseViewModel where T : class, IHasId, new()
    {
        #region Constructors
        public EnvViewModel(string? titleText = null)
        {
            DataList = new ThreadSafeObservableCollection<T>();
            Directory.CreateDirectory(tempFolderPath); // Ensure the folder exists
            string tableName = DbHelper.GetTableNameFromDbSet<T>();
            TitleText = titleText ?? $"Untitled_{tableName}_{DateTime.Now:yyyyMMdd_HHmmss}";
            tempJsonFile = Path.Combine(tempFolderPath, $"UpdateItem#{tableName}#{titleText}.json");
            CheckBoxClickCommand = new RelayCommand<T>(OnCheckBoxClicked);
            ImageClickCommand = new RelayCommand<T>(OnImageClick);
        }
        #endregion
        #region Properties for UI and Data Binding
        private double _lengthMax;
        private double _lengthMin;
        private double _factor;
        public double LengthMax
        {
            get => _lengthMax;
            set
            {
                if (_lengthMax != value)
                {
                    _lengthMax = value;
                    OnPropertyChanged(nameof(LengthMax));
                }
            }
        }
        public double LengthMin
        {
            get => _lengthMin;
            set
            {
                if (_lengthMin != value)
                {
                    _lengthMin = value;
                    OnPropertyChanged(nameof(LengthMin));
                }
            }
        }
        public double Factor
        {
            get => _factor;
            set
            {
                if (_factor != value)
                {
                    _factor = value;
                    OnPropertyChanged(nameof(Factor));
                }
            }
        }
        public ICommand ImageClickCommand { get; }
        private string textboxcolorjson = AppDbConfig.TextBoxColorJsonPathFile;
        public string PreviousValue = string.Empty; // Variable to store the previous value
        Uri baseUri = (Uri)Application.Current.Resources["BaseImageUri"];
        private bool _isDimVisible;
        public bool IsDimVisible
        {
            get => _isDimVisible;
            set => SetProperty(ref _isDimVisible, value);
        }
        private ObservableCollection<T> _JsonItems;
        public ObservableCollection<T> JsonItems
        {
            get => _JsonItems;
            set => SetProperty(ref _JsonItems, value);
        }

        

        private T _selectedImageItem;
        public T SelectedImageItem
        {
            get => _selectedImageItem;
            set => SetProperty(ref _selectedImageItem, value);
        }
        private string _imageSource, _imageSource2, _imageSource3;
        public string ImageSource
        {
            get { return _imageSource; }
            set
            {
                _imageSource = value;
                OnPropertyChanged(nameof(ImageSource));
            }
        }
        public string ImageSource2
        {
            get { return _imageSource2; }
            set
            {
                _imageSource2 = value;
                OnPropertyChanged(nameof(ImageSource2));
            }
        }
        public string ImageSource3
        {
            get { return _imageSource3; }
            set
            {
                _imageSource3 = value;
                OnPropertyChanged(nameof(ImageSource3));
            }
        }
        private bool _isPopupOpen;
        public bool IsPopupOpen
        {
            get => _isPopupOpen;
            set
            {
                _isPopupOpen = value;
                OnPropertyChanged(nameof(IsPopupOpen));
            }
        }
        private ThreadSafeObservableCollection<T> _dataList;
        public ThreadSafeObservableCollection<T> DataList
        {
            get => _dataList;
            set
            {
                if (_dataList != value)
                {
                    _dataList = value;
                    OnPropertyChanged(nameof(DataList));
                }
            }
        }
        private string TitleText;
        public string tempFolderPath = AppDbConfig.TempFolderPath;
        private string tempSettingPath = AppDbConfig.TempSettingPath;
        public string tempJsonFile, tempSettingFile;
        public ICommand CheckBoxClickCommand { get; }
        private ObservableCollection<EnvToriaiSentakuModel> _rowData;
        public ObservableCollection<EnvToriaiSentakuModel> RowData
        {
            get => _rowData;
            set
            {
                if (_rowData != value)
                {
                    _rowData = value;
                    OnPropertyChanged(nameof(RowData)); // Notify the view that RowData has changed
                }
            }
        }
        #endregion
        #region Methods for Data Loading and UI Creation
        public async Task<IEnumerable<T>> LoadTableDataAsync(Expression<Func<T, bool>> filter)
        {
            try
            {
                // Retrieve the data asynchronously using the provided filter
                var data = await GetJsonDataAsync(filter);

                // Return the data after filtering
                return data;
            }
            catch (Exception ex)
            {
                // Handle any exceptions and log them as necessary
                Console.WriteLine($"Error loading table data: {ex.Message}");
                return Enumerable.Empty<T>();  // Return an empty collection on error
            }
        }
        public StackPanel headerStackPanel()
        {
            // Create header with icon and text
            var questionMarkIcon = new System.Windows.Controls.Image
            {
                Source = new BitmapImage(new Uri(baseUri, "questionmark.png")),
                Width = 15,
                Height = 15,
                ToolTip = (string)Application.Current.Resources["str_katawakunisessuruhen"],
                Margin = new Thickness(10, 0, 0, 0)
            };

            var headerTextBlock = new TextBlock
            {
                Text = (string)Application.Current.Resources["str_sunpou1"],
                VerticalAlignment = VerticalAlignment.Center
            };

            var headerStackPanel = new StackPanel
            {
                Background = System.Windows.Media.Brushes.Transparent,
                Orientation = System.Windows.Controls.Orientation.Horizontal,
                HorizontalAlignment = HorizontalAlignment.Center,
                Children = { headerTextBlock, questionMarkIcon }
            };

            return headerStackPanel;
        }
        #endregion
        #region Database Operations
        public void SubmitData()
        {
            foreach (var jsonFile in Directory.GetFiles(tempFolderPath, "*.json"))
            {
                ProcessJsonFile(jsonFile);
            }
        }
        private void ProcessJsonFile(string jsonFile)
        {
            string tableName = ExtractTableNameFromFileName(jsonFile);

            if (!AppDbConfig.TableMappings.TryGetValue(tableName, out Type entityType))
                throw new InvalidOperationException($"Unknown table name: {tableName}");

            var envList = JsonHelper.ReadAndDeserializeJsonData(jsonFile, entityType);
            if (envList == null) return;

            var deleteList = JsonHelper.GetDeleteList(tableName, entityType, tempFolderPath);
            JsonHelper.PerformDatabaseUpdate(tableName, entityType, envList, deleteList);
        }
        public async Task<List<T>> LoadDataFromDatabaseToJson<T>(Expression<Func<T, bool>> whereCondition = null) where T : class, new()
        {
            try
            {
                // Fetch data from the database
                var data = await DbHelper.LoadDataFromDatabaseAsync(whereCondition, tempJsonFile, TitleText, "Spec");

                // If data is not empty, write it to the JSON file
                if (data.Any())
                {
                    await WriteDataToJsonFileAsync(data);
                    return data;
                }
                return null;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"エラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
                return null;
            }
        }
        public async Task<List<T>> LoadDataFromDatabase<T>(Expression<Func<T, bool>> whereCondition = null) where T : class, new()
        {
            try
            {
                // Fetch data from the database
                var data = await DbHelper.LoadDataFromDatabaseAsync(whereCondition);

                // If data is not empty, write it to the JSON file
                if (data.Any())
                {
                    await WriteDataToJsonFileAsync(data);
                    return data;
                }
                return null;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"エラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
                return null;
            }
        }
        private async Task WriteDataToJsonFileAsync<T>(List<T> data)
        {
            // Write the data to the JSON file asynchronously
            await JsonHelper.WriteToJsonFileAsync(tempJsonFile, data);
        }
        #endregion
        #region JSON Operations
        // Fetch data from Database
        public async Task LoadDataFromJsonToDataListAsync()
        {
            var data = await GetJsonDataAsync<T>();
            DataList = new ThreadSafeObservableCollection<T>(data);
        }
        private void OnCheckBoxClicked(T model)
        {
            if (model != null)
            {
                UpdateCheckBoxState(DataList);
            }
        }

        /// <summary>
        /// Generic method to update the JSON file for any model type.
        /// </summary>
        public void UpdateCheckBoxState<T>(ObservableCollection<T> dataList)
        {
            UpdateJsonFile(dataList);
        }
        private void OnImageClick(T sepModel)
        {
            IsDimVisible = true;
            SelectedImageItem = sepModel;
        }
        public void ImageTextBox_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (sender is TextBox textBox)
            {
                if (PreviousValue != string.Empty && textBox.Text == "0")
                {
                    // Show an alert message to the user
                    MessageBox.Show("Value cannot be zero.", "Input Error", MessageBoxButton.OK, MessageBoxImage.Warning);

                    // Set the TextBox value to the previous valid value
                    textBox.Text = PreviousValue;
                    PreviousValue = string.Empty;
                }
                else
                {
                    string propertyName = textBox.Name;

                    // Use reflection to get the property
                    var property = typeof(T).GetProperty(propertyName);

                    if (property != null)
                    {
                        // Check the property type and assign the value
                        if (property.PropertyType == typeof(string))
                        {
                            property.SetValue(SelectedImageItem, textBox.Text);
                        }
                        else if (double.TryParse(textBox.Text, out double newValue))
                        {
                            property.SetValue(SelectedImageItem, newValue);
                        }

                        // Update the collection and JSON file
                        var index = JsonItems.IndexOf(SelectedImageItem);
                        if (index >= 0)
                        {
                            JsonItems[index] = SelectedImageItem;
                        }
                        AddtoJsonFile(JsonItems.ToList());
                    }
                }
            }  
        }
        public async Task AddtoJsonFile<T>(List<T> updatedList) where T : class
        {
            if (updatedList != null)
            {
                await JsonHelper.AddTemptoJsonFile(updatedList, tempJsonFile);
            }
        }
        public async Task<IEnumerable<T>> GetJsonDataAsync<T>(Expression<Func<T, bool>> whereCondition = null) where T : class, IHasId, new()
        {
            await LoadDataFromDatabaseToJson<T>();
            return await ReadAndFilterJsonDataAsync(whereCondition);
        }
        public async Task<IEnumerable<T>> ReadAndFilterJsonDataAsync<T>(Expression<Func<T, bool>> whereCondition = null) where T : class, new()
        {
            // Validate the existence of the JSON file
            if (!File.Exists(tempJsonFile))
            {
                //Console.WriteLine($"Warning: The file '{tempJsonFile}' was not found.");
                return Enumerable.Empty<T>();
            }

            // Read JSON file content
            string jsonData;
            using (var stream = new FileStream(tempJsonFile, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
            using (var reader = new StreamReader(stream))
            {
                jsonData = await reader.ReadToEndAsync();
            }

            // Handle empty or invalid JSON
            if (string.IsNullOrWhiteSpace(jsonData) || !JsonHelper.IsValidJson(jsonData))
            {
                Console.WriteLine("Warning: JSON file is empty or corrupted.");
                return Enumerable.Empty<T>();
            }

            // Deserialize JSON data
            var items = JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>();

            // Apply filtering if a condition is provided
            if (whereCondition != null)
            {
                items = items.AsQueryable().Where(whereCondition).ToList();
            }
            return items;
        }
        // Reading and deserializing JSON data
        public async Task<List<T>> ReadJsonData(string filePath)
        {
            if (!File.Exists(filePath))
            {
                MessageBox.Show("JSON file not found.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
                return new List<T>();
            }

            var json = await File.ReadAllTextAsync(filePath);
            return JsonConvert.DeserializeObject<List<T>>(json) ?? new List<T>();
        }
        public async Task RemoveDataFromJsonAsync<T>(T selectedItem) where T : class, IHasId
        {
            // Read JSON data and deserialize it
            var jsonData = await File.ReadAllTextAsync(tempJsonFile);
            if (string.IsNullOrWhiteSpace(jsonData)) return;

            var itemList = JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>();

            // Determine the item to remove using IdTemp or Id
            var idTempProperty = typeof(T).GetProperty("IdTemp");
            var itemToRemove = idTempProperty != null
                ? itemList.FirstOrDefault(item => idTempProperty.GetValue(item)?.Equals(idTempProperty.GetValue(selectedItem)) == true)
                : itemList.FirstOrDefault(item => item.Id == selectedItem.Id);

            if (itemToRemove == null) return;

            itemList.Remove(itemToRemove);

            // Handle the deletion of the item
            if (itemToRemove.Id != 0)
            {
                string deleteFilePath = Path.Combine(tempFolderPath, $"Deleteitem#{DbHelper.GetTableNameFromDbSet<T>()}#.json");

                var existingDeletedItems = File.Exists(deleteFilePath)
                    ? JsonConvert.DeserializeObject<List<T>>(await File.ReadAllTextAsync(deleteFilePath)) ?? new List<T>()
                    : new List<T>();

                existingDeletedItems.Add(itemToRemove);
                await File.WriteAllTextAsync(deleteFilePath, JsonConvert.SerializeObject(existingDeletedItems, Formatting.Indented));
            }

            await AddtoJsonFile(itemList);
            LogDeletion(itemToRemove); 
        }

        // Determines if two items match based on their interface properties
        public bool IsMatch<T>(T item, T selectedItem) where T : class
        {
            if (item == null || selectedItem == null)
            {
                return false;
            }

            // Use reflection to get all properties of the type
            var properties = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance);

            foreach (var property in properties)
            {
                // Get values of the property from both objects
                var itemValue = property.GetValue(item);
                var selectedItemValue = property.GetValue(selectedItem);

                // Check for equality
                if (!Equals(itemValue, selectedItemValue))
                {
                    return false; // If any property value doesn't match, return false
                }
            }

            return true; // All properties match
        }
        public async Task UpdateJsonFileAsync<T>(IEnumerable<T> items, Func<T, bool> matchCondition)
        {
            try
            {
                // Load the existing data from the JSON file
                List<T> existingData = new List<T>();

                if (File.Exists(tempJsonFile))
                {
                    string existingJson = await File.ReadAllTextAsync(tempJsonFile);
                    existingData = Newtonsoft.Json.JsonConvert.DeserializeObject<List<T>>(existingJson) ?? new List<T>();
                }

                // Replace matching items with new ones
                foreach (var newItem in items)
                {
                    var existingItem = existingData.FirstOrDefault(matchCondition);
                    if (existingItem != null)
                    {
                        // Replace the existing item with the new one
                        int index = existingData.IndexOf(existingItem);
                        if (index >= 0)
                        {
                            existingData[index] = newItem;
                        }
                    }
                    else
                    {
                        // If no match found, add it as a new entry
                        existingData.Add(newItem);
                    }
                }

                // Serialize and save the updated data back to the JSON file
                string updatedJson = Newtonsoft.Json.JsonConvert.SerializeObject(existingData, Newtonsoft.Json.Formatting.Indented);
                await File.WriteAllTextAsync(tempJsonFile, updatedJson);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error updating JSON file: {ex.Message}");
            }
        }

        public async Task UpdateJsonFileAsync<T>(IEnumerable<T> items)
        {
            // Serialize and save to JSON
            string json = Newtonsoft.Json.JsonConvert.SerializeObject(items, Newtonsoft.Json.Formatting.Indented);
            File.WriteAllText(tempJsonFile, json);
        }
        public void UpdateJsonFile<T>(IEnumerable<T> items)
        {
            // Serialize and save to JSON
            string json = Newtonsoft.Json.JsonConvert.SerializeObject(items, Newtonsoft.Json.Formatting.Indented);
            File.WriteAllText(tempJsonFile, json);
        }
        public void UpdateJsonFile<T>()
        {
            // Serialize and save to JSON
            string json = Newtonsoft.Json.JsonConvert.SerializeObject(DataList, Newtonsoft.Json.Formatting.Indented);
            File.WriteAllText(tempJsonFile, json);
        }
        public void UpdateJsonFileWithBlob<T>(T selectedBeam, Dictionary<string, object> updatedValues, Dictionary<string, object> conditions) where T : class
        {
            // Read the existing data from the JSON files
            var jsonData = File.ReadAllText(tempJsonFile);  /// cannot use StreamReader(tempJsonFile) at here will get problem
            if (string.IsNullOrWhiteSpace(jsonData)) return; // Handle empty files gracefully

            // Extract the table name from the file name and get the corresponding entity type
            string tableName = ExtractTableNameFromFileName(tempJsonFile);
            Type entityType = AppDbConfig.TableMappings[tableName];

            // Deserialize the JSON data into a list of the correct entity type
            var genericListType = typeof(List<>).MakeGenericType(entityType);
            var eitemList = JsonConvert.DeserializeObject(jsonData, genericListType);

            // Ensure the list is not null
            if (eitemList == null) return;

            // Convert the deserialized list to IEnumerable of the correct type
            if (eitemList is IEnumerable itemList)
            {
                // Find the item that matches the conditions (e.g., by Id)
                var conditionKey = conditions.Keys.First();
                var conditionValue = conditions[conditionKey];

                // Find the item based on the Id (or other conditions)
                var itemToUpdate = itemList.Cast<object>().FirstOrDefault(item => GetItemId(item).Equals(conditionValue));

                if (itemToUpdate != null)
                {
                    // Update the item with new values from updatedValues (if necessary)
                    foreach (var kvp in updatedValues)
                    {
                        SetPropertyValue(itemToUpdate, kvp.Key, kvp.Value);
                    }

                    // Save the updated list back to the JSON file ///// cannot use AddtoJsonFile(itemList.Cast<object>().ToList()); at here will get problem
                    UpdateJsonFile(itemList.Cast<object>().ToList());
                }
            }
        }

        /// <summary>
        /// Updates a JSON file with specified conditions and updated values for the selected beam.
        /// The method first reads the JSON data, then searches for an item matching the provided condition, 
        /// and updates it with the specified values. Finally, the updated data is written back to the JSON file.
        /// </summary>
        /// <typeparam name="T">The type of the selected beam.</typeparam>
        /// <param name="selectedBeam">The selected beam object to update.</param>
        /// <param name="updatedValues">The dictionary of values to update.</param>
        /// <param name="conditions">The dictionary containing conditions for identifying the item to update.</param>
        public async Task UpdateJsonFileWithConditions<T>(T selectedBeam, Dictionary<string, object> updatedValues, Dictionary<string, object> conditions) where T : class
        {
            try
            {
                // Step 1: Read the JSON file data
                string jsonData = await ReadJsonFileAsync();
                if (string.IsNullOrWhiteSpace(jsonData))
                {
                    Console.WriteLine("Warning: JSON file could not be read. No updates were made.");
                    return;
                }

                // Step 2: Extract table name and find corresponding entity type
                if (!TryGetEntityTypeFromTableName(out Type entityType))
                {
                    Console.WriteLine("Warning: Entity type not found for table name.");
                    return;
                }

                // Step 3: Deserialize JSON data to a list of the correct entity type
                var eitemList = DeserializeJsonDataToList(jsonData, entityType);
                if (eitemList == null)
                {
                    Console.WriteLine("Warning: JSON deserialization failed.");
                    return;
                }

                // Step 4: Apply conditions to find the item to update
                var itemToUpdate = FindItemToUpdate(eitemList as IEnumerable<object>, conditions); // Explicit cast to IEnumerable<object>
                if (itemToUpdate == null)
                {
                    Console.WriteLine("Warning: No matching item found for update.");
                    return;
                }

                // Step 5: Update item properties
                UpdateItemProperties(itemToUpdate, updatedValues);

                // Step 6: Save the updated list back to the JSON file
                await SaveUpdatedDataToFile(eitemList as IEnumerable<object>); // Explicit cast to IEnumerable<object>
                Console.WriteLine("Update successful.");
            }
            catch (Exception ex)
            {
                // Log the exception
                Console.WriteLine($"Error: {ex.Message}");
                // Optionally, show a user-friendly message
                MessageBox.Show("An error occurred while updating the JSON file. Please try again later.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }

        /// <summary>
        /// Reads the JSON file asynchronously.
        /// </summary>
        /// <returns>The content of the JSON file as a string.</returns>
        private async Task<string> ReadJsonFileAsync()
        {
            try
            {
                using (var fileStream = new FileStream(tempJsonFile, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
                using (var reader = new StreamReader(fileStream))
                {
                    return await reader.ReadToEndAsync();
                }
            }
            catch (IOException ex)
            {
                // Handle file access errors
                Console.WriteLine($"Error reading file: {ex.Message}");
                return null;
            }
        }

        /// <summary>
        /// Attempts to extract the entity type from the table name derived from the file name.
        /// </summary>
        /// <param name="entityType">The entity type corresponding to the table name.</param>
        /// <returns>True if entity type is found, otherwise false.</returns>
        private bool TryGetEntityTypeFromTableName(out Type entityType)
        {
            string tableName = ExtractTableNameFromFileName(tempJsonFile);
            return AppDbConfig.TableMappings.TryGetValue(tableName, out entityType);
        }

        /// <summary>
        /// Deserializes JSON data into a list of entities of the specified type.
        /// </summary>
        /// <param name="jsonData">The raw JSON data to deserialize.</param>
        /// <param name="entityType">The type of the entities to deserialize into.</param>
        /// <returns>A list of entities, or null if deserialization fails.</returns>
        private object DeserializeJsonDataToList(string jsonData, Type entityType)
        {
            try
            {
                var genericListType = typeof(List<>).MakeGenericType(entityType);
                return JsonConvert.DeserializeObject(jsonData, genericListType);
            }
            catch (JsonException ex)
            {
                Console.WriteLine($"Error deserializing JSON: {ex.Message}");
                return null;
            }
        }

        /// <summary>
        /// Finds the item to update based on the provided conditions.
        /// </summary>
        /// <param name="itemList">The list of items to search through.</param>
        /// <param name="conditions">The conditions for finding the item to update.</param>
        /// <returns>The item to update, or null if no matching item is found.</returns>
        private object FindItemToUpdate(IEnumerable<object> itemList, Dictionary<string, object> conditions)
        {
            try
            {
                var conditionKey = conditions.Keys.First();
                var conditionValue = conditions[conditionKey];

                return itemList?.FirstOrDefault(item => GetItemId(item)?.ToString() == conditionValue?.ToString());
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error finding item to update: {ex.Message}");
                return null;
            }
        }

        /// <summary>
        /// Updates the properties of the specified item using the provided values.
        /// </summary>
        /// <param name="itemToUpdate">The item to update.</param>
        /// <param name="updatedValues">The dictionary of values to update.</param>
        private void UpdateItemProperties(object itemToUpdate, Dictionary<string, object> updatedValues)
        {
            foreach (var kvp in updatedValues)
            {
                SetPropertyValue(itemToUpdate, kvp.Key, kvp.Value);
            }
        }

        /// <summary>
        /// Saves the updated item list back to the JSON file asynchronously.
        /// </summary>
        /// <param name="itemList">The updated list of items.</param>
        private async Task SaveUpdatedDataToFile(IEnumerable<object> itemList)
        {
            try
            {
                AddtoJsonFile(itemList.ToList());
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error saving to JSON file: {ex.Message}");
            }
        }

        #endregion
        #region Helper Methods
        private object GetItemId(object item)
        {
            // Get the actual type of the item
            var itemType = item.GetType();

            // Use BindingFlags to get the 'Id' property from the item's actual type
            var propertyInfo = itemType.GetProperty("Id", BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.FlattenHierarchy);

            // Check if the property exists and return its value
            return propertyInfo?.GetValue(item);
        }

        private void SetPropertyValue(object item, string propertyName, object value)
        {
            var itemType = item.GetType();

            // Get the property info for the specified property name
            var propertyInfo = itemType.GetProperty(propertyName);
            if (propertyInfo != null && propertyInfo.CanWrite)
            {
                var targetType = propertyInfo.PropertyType;

                // Handle nullable types
                if (targetType.IsGenericType && targetType.GetGenericTypeDefinition() == typeof(Nullable<>))
                {
                    if (value == null || string.IsNullOrEmpty(value.ToString()))
                    {
                        // If value is null or empty, assign null
                        propertyInfo.SetValue(item, null);
                    }
                    else
                    {
                        // Convert to the underlying type of the nullable
                        var underlyingType = Nullable.GetUnderlyingType(targetType);
                        object convertedValue;
                        try
                        {
                            convertedValue = Convert.ChangeType(value, underlyingType);
                        }
                        catch
                        {
                            convertedValue = null; // Ignore errors and set a default value (null)
                        }
                        propertyInfo.SetValue(item, convertedValue);
                    }
                }
                else
                {
                    // Non-nullable types
                    var convertedValue = Convert.ChangeType(value, targetType);
                    propertyInfo.SetValue(item, convertedValue);
                }
            }
        }


        private void LogDeletion<T>(T deletedItem) where T : class
        {
            Console.WriteLine($"Item deleted: {JsonConvert.SerializeObject(deletedItem)}");
        }
        public void DeleteTempFolder()
        {
            if (Directory.Exists(tempFolderPath))
            {
                try
                {
                    Directory.Delete(tempFolderPath, true); // The 'true' parameter ensures recursive deletion
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"Failed to delete temporary folder: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
                }
            }
        }
        private string ExtractTableNameFromFileName(string fileName)
        {
            // Extract the table name from the file, i.e., "DeleteItem#tableName#.json" -> "tableName"
            var parts = fileName.Split('#');
            return parts.Length > 1 ? parts[1] : string.Empty;
        }
        private Dictionary<string, DateTime> lastEditTimes = new Dictionary<string, DateTime>();
        public void HandleCellEditEnding<T>(DataGridCellEditEndingEventArgs e, DataGrid editedDataGrid, DataGrid otherDataGrid, DataGrid other2DataGrid)
                where T : class, IHasId, new()
        {
            if (e.Row.Item is T editedItem)
            {
                string itemId = editedItem.Id.ToString();
                DateTime currentTime = DateTime.Now;

                // Avoid redundant updates if the item was recently edited
                if (lastEditTimes.TryGetValue(itemId, out DateTime lastEditTime) &&
                    (currentTime - lastEditTime).TotalMilliseconds <= 100)
                {
                    return; // Skip update if edited too soon
                }

                lastEditTimes[itemId] = currentTime;

                // Commit the cell edit to apply changes
                editedDataGrid.CommitEdit(DataGridEditingUnit.Row, true);

                // Combine items from all data grids
                var combinedItems = new List<T>();

                // Safely get items from each DataGrid
                combinedItems.AddRange((editedDataGrid.ItemsSource as List<T>) ?? new List<T>());
                combinedItems.AddRange((otherDataGrid?.ItemsSource as List<T>) ?? new List<T>());
                combinedItems.AddRange((other2DataGrid?.ItemsSource as List<T>) ?? new List<T>());

                // Update the JSON file with the combined data
                if (combinedItems.Any())
                {
                    UpdateJsonFile(combinedItems);
                }
            }
        }
        #endregion
        public async Task<List<T>> LoadTableDataAsync()
        {
            if (!File.Exists(tempJsonFile)) return new List<T>();

            using (var reader = new StreamReader(tempJsonFile))
            {
                string jsonData = await reader.ReadToEndAsync();
                return JsonConvert.DeserializeObject<List<T>>(jsonData) ?? new List<T>();
            }
        }
        public async Task SaveTableDataAsync(List<T> updatedData)
        {
            string updatedJson = JsonConvert.SerializeObject(updatedData, Formatting.Indented);
            await File.WriteAllTextAsync(tempJsonFile, updatedJson);
        }
    }
}

```

## EnvKoukanBeamView.xaml.cs
```csharp
using Fw.Data;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Diagnostics;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using Button = System.Windows.Controls.Button;
using Binding = System.Windows.Data.Binding;
using Rectangle = System.Windows.Shapes.Rectangle;
using ComboBox = System.Windows.Controls.ComboBox;
using Point = System.Windows.Point;
using System.Windows.Shapes;
using MouseEventArgs = System.Windows.Input.MouseEventArgs;
using Application = System.Windows.Application;
using System.Threading.Tasks;
using System.Windows.Threading;
using System.Text.RegularExpressions;
using System.Windows.Media;
using Brushes = System.Windows.Media.Brushes;
using Brush = System.Windows.Media.Brush;


namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvKoukanBeamView : System.Windows.Controls.UserControl
    {
        private readonly EnvViewModel<EnvKoukannokumiawaseModel> viewModel;
        private EnvViewModel<EnvKoukanBeamModel> viewModelBeam;
        private EnvViewModel<EnvKoukanModel> _viewModel;
        private EnvViewModel<EnvKihonbuzaiModel> viewModelKihonbuzai;

        private static Button deleteButton, addButton;
        private static ComboBox lengthComboBox;

        private double newLeft, newTop, myTop;
        private double remainGap = 0.0;

        public static event RoutedEventHandler ReCreateBeams;
        //public static event EventHandler<BeamUpdateEventArgs> UpdateBeamToJson;

        public delegate Task AsyncBeamUpdateEventHandler(object sender, BeamUpdateEventArgs e);
        public static event AsyncBeamUpdateEventHandler UpdateBeamToJsonAsync;
        /// <summary>
        /// Initializes the EnvKoukanBeamView.
        /// - Sets up the ViewModels, BeamHelper, and event handlers.
        /// </summary>
        public EnvKoukanBeamView()
        {

            InitializeComponent();

            try
            {
                InitializeViewModels();
                ConfigureBeamHelper();
                AttachEventHandlers();
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error initializing EnvKoukanBeamView: {ex.Message}");
            }
        }
        /// <summary>
        /// Initializes the ViewModels for different data models used in the application.
        /// - This includes initializing the ViewModel for EnvKoukan, EnvKoukanBeam, and EnvKihonbuzai.
        /// </summary>
        private void InitializeViewModels()
        {
            _viewModel = new EnvViewModel<EnvKoukanModel>("鋼管");
            viewModelBeam = new EnvViewModel<EnvKoukanBeamModel>("KoukanBeam"); // must set to KoukanBeam otherwise the data will get saved into diffe json file
            viewModelKihonbuzai = new EnvViewModel<EnvKihonbuzaiModel>();
        }
        /// <summary>
        /// Configures the BeamHelper for use in the application.
        /// - Sets the specification to "KoukanBeam", associates the appropriate ViewModel, and initializes the BeamHelper.
        /// </summary>
        private void ConfigureBeamHelper()
        {
            BeamHelper.Spec = "KoukanBeam";
            BeamHelper.viewModel = viewModelBeam;
            BeamHelper.Initialize(beamCanvas);
        }
        /// <summary>
        /// Attaches event handlers to the BeamHelper for handling beam interaction events.
        /// </summary>
        private void AttachEventHandlers()
        {
            BeamHelper.Beam_MouseMove += async (s, e) => await Beam_MouseMove(s, e);
            BeamHelper.Beam_MouseUp += async (s, e) => await Beam_MouseUp(s, e);
            BeamHelper.Beam_MouseLeftButtonDown += Beam_MouseLeftButtonDown;
            BeamHelper.Beam_MouseRightButtonDown += async (s, e) => await Beam_MouseRightButtonDown(s, e);
        }
        /// <summary>
        /// Handles the right mouse button down event for beams.
        /// - Removes any existing UI elements and creates new UI elements at the mouse position.
        /// </summary>
        private async Task Beam_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
        {
            try
            {
                await BeamHelper._clickLock.WaitAsync();
                await RemovePreviousUIElements();
                Point mousePosition = e.GetPosition(beamCanvas);

                if (sender is Rectangle beam)
                {
                    var a = BeamHelper.beamLabels[beam];
                    BeamHelper.Label = a.Text;
                }
                CreateUIElements(mousePosition);
            }
            finally
            {
                BeamHelper._clickLock.Release();
            }
        }

        /// <summary>
        /// Creates UI elements like the length ComboBox, add button, and delete button at the specified mouse position.
        /// </summary>
        /// <param name="mousePosition">The position at which the UI elements should be placed.</param>
        /// <returns>A task that completes the creation of the UI elements asynchronously.</returns>
        private async Task CreateUIElements(Point mousePosition)
        {
            await CreateLengthComboBox(mousePosition);
            addButton = new Button
            {
                Content = "追加",
                Width = 60,
                Height = 30
            };
            addButton.Height = 0;
            if (remainGap > 0)
            {
                CreateAddButton(mousePosition);
                addButton.Height = 30;
            }
            CreateDeleteButton(mousePosition);
        }
        /// <summary>
        /// Draws partition scale markers on the beam canvas.
        /// - Clears existing ellipses and adds new dots at intervals based on the given length and factor.
        /// </summary>
        /// <param name="lengthMax">The maximum length of the beam.</param>
        /// <param name="factor">The scaling factor for the beam.</param>
        public void DrawPartitionScale(double lengthMax, double factor)
        {
            ClearEllipses();

            for (double pos = (300 * factor) - 5; pos <= lengthMax * factor; pos += 600 * factor)
                AddDotsAt(pos);
        }
        /// <summary>
        /// Clears all ellipse elements (dots) from the beam canvas.
        /// </summary>
        private void ClearEllipses() =>
            beamCanvas.Children
                .OfType<Ellipse>()
                .ToList()
                .ForEach(e => beamCanvas.Children.Remove(e));
        /// <summary>
        /// Adds dots at the specified position on the beam canvas.
        /// - Adds dots at two vertical positions (top and bottom) based on the provided X-coordinate.
        /// </summary>
        /// <param name="x">The X-coordinate where the dots should be placed.</param>
        private void AddDotsAt(double x)
        {
            AddDot(x, 65);   // Top
            AddDot(x, 215);  // Bottom
        }
        /// <summary>
        /// Adds a single dot (ellipse) at the specified position on the beam canvas.
        /// </summary>
        /// <param name="x">The X-coordinate of the dot.</param>
        /// <param name="y">The Y-coordinate of the dot.</param>
        private void AddDot(double x, double y)
        {
            var dot = new Ellipse { Style = (Style)FindResource("EllipseStyle") };
            Canvas.SetLeft(dot, x);
            Canvas.SetTop(dot, y);
            beamCanvas.Children.Add(dot);
        }
        /// <summary>
        /// Creates a beam with the specified parameters and assigns a unique name.
        /// </summary>
        /// <param name="id">Unique ID for the beam.</param>
        /// <param name="leftPosition">The X position on the canvas.</param>
        /// <param name="topPosition">The Y position on the canvas.</param>
        /// <param name="width">The visual width of the beam.</param>
        /// <param name="factor">Scaling factor to apply.</param>
        /// <param name="label">Text label associated with the beam.</param>
        /// <param name="deleteable">Flag indicating whether the beam can be deleted (0 = false, 1 = true).</param>
        public async Task CreateBeam(long id, double leftPosition, double topPosition, double width, double factor, string label, int deleteable)
        {
            try
            {
                // Create the beam asynchronously, but block here to wait for completion
                await BeamHelper.CreateBeamAsync(
                    id: id,
                    leftPosition: leftPosition,
                    topPosition: topPosition,
                    width: width,
                    height: 20,
                    factor: factor,
                    label: label,
                    deleteable: deleteable,
                    insertToJson: false
                );

                // Assign a unique name for identification (Important if you removed it you will not able to update the json data)
                BeamHelper.newBeam.Name = $"PotatoBeam_{id}";
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error creating beam: {ex.Message}");

            }
        }
        /// <summary>
        /// Creates a ComboBox near the mouse to select beam length. 
        /// Filters values from JSON data and binds to the ComboBox.
        /// </summary>
        private async Task CreateLengthComboBox(Point mousePosition)
        {
            try
            {
                CleanupPreviousComboBox();
                InitializeComboBox(mousePosition);

                double sangiLength = await GetSangiLengthAsync();
                await _viewModel.LoadDataFromJsonToDataListAsync();

                SetComboBoxItems(sangiLength);
                BeamHelper._beamCanvas.Children.Add(lengthComboBox);
            }
            catch (Exception ex)
            {
                HandleComboBoxError(ex);
            }
        }
        /// <summary>
        /// This method cleans up the previously created ComboBox (`lengthComboBox`) by removing it from the canvas 
        /// and resetting the reference to null. It ensures that any existing ComboBox is removed before a new one 
        /// is created, preventing multiple ComboBoxes from overlapping on the canvas.
        /// </summary>
        private void CleanupPreviousComboBox()
        {
            if (lengthComboBox == null) return;

            BeamHelper._beamCanvas.Children.Remove(lengthComboBox);
            lengthComboBox = null;
        }
        /// <summary>
        /// Initializes a new ComboBox (`lengthComboBox`) with specified width, height, and display settings. 
        /// It positions the ComboBox on the canvas at a specific location determined by the provided `position` parameter. 
        /// The ComboBox is configured to handle selection changes via the `LengthComboBox_SelectionChanged` event handler.
        /// </summary>
        /// <param name="position">The position on the canvas where the ComboBox should be placed.</param>
        private void InitializeComboBox(Point position)
        {
            lengthComboBox = new ComboBox
            {
                Width = 60,
                Height = 30,
                DisplayMemberPath = "Title"
            };

            Canvas.SetLeft(lengthComboBox, position.X + 5);
            Canvas.SetTop(lengthComboBox, position.Y - 50);
            lengthComboBox.SelectionChanged += async (s, e) => await LengthComboBox_SelectionChanged(s, e);
        }
        /// <summary>
        /// Asynchronously retrieves the `SangiSaicho` value from the database. This value represents a predefined beam length
        /// (sangi length) that can be used in further calculations or as a default option when populating the ComboBox.
        /// It fetches the data from a model (`EnvKihonbuzaiModel`) that contains this value and returns the result.
        /// </summary>
        /// <returns>A task that returns the `SangiSaicho` value (beam length) retrieved from the database, or 0 if no value is found.</returns>
        private async Task<double> GetSangiLengthAsync()
        {
            var result = await viewModelKihonbuzai.LoadDataFromDatabase<EnvKihonbuzaiModel>(x => x.Id == 1);
            return result.FirstOrDefault()?.SangiSaicho ?? 0.0;
        }
        /// <summary>
        /// This method is responsible for populating a ComboBox with valid beam length options (`sangiLength`) 
        /// based on the currently selected beam and other beams placed on the canvas.
        /// 
        /// The core logic calculates the total beam width that exists on the same horizontal (Y-axis) level 
        /// as the selected beam. It excludes the selected beam itself from being re-evaluated but includes its width. 
        /// Once total beam width is calculated, it checks how much remaining width is available on the canvas
        /// (based on BeamHelper.LengthMax and BeamHelper.Factor) to determine whether the new sangiLength can fit.
        /// 
        /// If the sangiLength can fit into the available width, it will be added to the list. 
        /// Additionally, if part of the selected beam’s width can be reused, a new length option will be generated and added.
        /// Finally, the method adds existing predefined options (`GetFilteredDataList()`) and sets everything 
        /// as the `ItemsSource` of `lengthComboBox`.
        /// 
        /// The method uses exception handling to prevent runtime failures due to UI inconsistencies, such as null or 
        /// missing beam elements, and logs error details for debugging or user display.
        /// </summary>
        /// <param name="sangiLength">The requested beam length to evaluate and possibly add as an option.</param>
        private void SetComboBoxItems(double sangiLength)
        {
            try
            {
                // Ensure that selectedBeam exists
                if (BeamHelper.selectedBeam == null)
                {
                    Console.WriteLine("[Warning] No selected beam found. ComboBox will not be populated.");
                    return;
                }

                // Get key parameters for calculation
                var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(sangiLength);

                //Console.WriteLine($"[Info] Available beam width: {availableWidth}");

                var items = new List<EnvKoukanModel>();

                // Try to add user-defined sangiLength if it fits
                if (sangiLength > 0)
                {
                    TryAddSangiItem(items, sangiLength, availableWidth, factor, gap);
                }

                var availablespace = selectedItemWidth + gap;
                double roundedUp = Math.Ceiling(availablespace);
                // Get the filtered list and apply additional condition
                var filteredItems = GetFilteredDataList()
                    .Where(item => item.Dim3 <= roundedUp)
                    .ToList();

                // Append the filtered items
                items.AddRange(filteredItems);

                // Set the ComboBox source
                lengthComboBox.ItemsSource = items;
            }
            catch (Exception ex)
            {
                // Log error to console (or replace with real logger if available)
                Console.WriteLine($"[Error] Failed to populate ComboBox items: {ex.Message}");
            }
        }
        /// <summary>
        /// Calculates key layout parameters for determining whether a beam of a specified length (`sangiLength`) 
        /// can fit into the available space on the canvas. It calculates the total width of all beams at the same 
        /// horizontal level, the width of the selected beam, and the remaining space available on the canvas. 
        /// The method also factors in scaling and available space for the new beam.
        /// </summary>
        /// <param name="sangiLength">The requested beam length to evaluate for fitting within the available space.</param>
        /// <returns>A tuple containing the available width, gap, scaling factor, selected beam width, and the Y-axis position of the selected beam.</returns>
        private (double availableWidth, double gap, double factor, double selectedItemWidth, double myTop) CalculateBeamLayoutParameters(double sangiLength)
        {
            double factor = BeamHelper.Factor;
            myTop = Canvas.GetTop(BeamHelper.selectedBeam);
            double totalBeamWidth = CalculateTotalBeamWidth(myTop);
            double selectedItemWidth = BeamHelper.selectedBeam.Width / factor;
            double gap = BeamHelper.LengthMax - (totalBeamWidth / factor);
            double availableWidth = BeamHelper.LengthMax - (totalBeamWidth / factor) - sangiLength + selectedItemWidth;

            if(gap>=0)
            remainGap = gap;

            return (availableWidth, gap, factor, selectedItemWidth, myTop);
        }
        /// <summary>
        /// Calculates the total beam width of all beams located at the same Y-coordinate (myTop) 
        /// on the canvas, including the selected beam.
        /// </summary>
        /// <param name="myTop">The Y position of the selected beam.</param>
        /// <returns>The total beam width in pixels (not yet divided by factor).</returns>
        private double CalculateTotalBeamWidth(double myTop)
        {
            return BeamHelper._beamCanvas.Children.OfType<Rectangle>()
                .Where(beam => beam != BeamHelper.selectedBeam && Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
                .Sum(beam => beam.Width) + BeamHelper.selectedBeam.Width;
        }
        /// <summary>
        /// Attempts to add a new Sangi item based on the available space, taking into account the existing beam width and gap.
        /// </summary>
        /// <param name="items">The list of existing items to which the new item will be added.</param>
        /// <param name="sangiLength">The length of the new Sangi item to be added.</param>
        /// <param name="availableWidth">The remaining available width where the Sangi item could fit.</param>
        /// <param name="factor">The factor used to adjust the beam width for certain conditions.</param>
        /// <param name="gap">The gap available for reusing the existing beam's space.</param>
        private void TryAddSangiItem(List<EnvKoukanModel> items, double sangiLength, double availableWidth, double factor, double gap)
        {
            double newWidth;

            if (availableWidth >= 0)
            {
                // Case 1: Full item can fit within the available width
                newWidth = sangiLength;
            }
            else
            {
                // Case 2, 3, and 4: Reuse space with gap or fallback item width
                newWidth = gap > 0
                    ? (gap < sangiLength
                        ? gap + (BeamHelper.selectedBeam.Width / factor)  // Case 2: Partial reuse of beam space
                        : sangiLength)                                    // Case 3: Full item can fit in gap
                    : BeamHelper.selectedBeam.Width / factor;             // Case 4: No space available, fallback to factor width
            }

            items.Add(CreateSangiItem(newWidth));
        }
        /// <summary>
        /// Checks if the provided beam length (`length`) is valid based on the maximum allowable length defined in `BeamHelper.LengthMax`.
        /// The method returns `true` if the length is less than `BeamHelper.LengthMax` and `false` otherwise.
        /// </summary>
        /// <param name="length">The beam length to check for validity.</param>
        /// <returns>A boolean indicating whether the beam length is valid.</returns>
        private bool IsValidLength(double length) => length < BeamHelper.LengthMax;
        /// <summary>
        /// Creates a new `EnvKoukanModel` instance representing a beam of length `length` with the title "桟木" (which means 'beam'). 
        /// The `Dim3` property is set to the provided length.
        /// </summary>
        /// <param name="length">The length of the beam represented by the new `EnvKoukanModel` instance.</param>
        /// <returns>A new `EnvKoukanModel` object with the provided length and the title "桟木".</returns>
        private EnvKoukanModel CreateSangiItem(double length) => new()
        {
            Title = "桟木",
            Dim3 = length
        };
        /// <summary>
        /// Retrieves a filtered list of `EnvKoukanModel` items from the `_viewModel.DataList` where each item's `Dim3` value 
        /// is valid (i.e., less than `BeamHelper.LengthMax`), based on the `IsValidLength` method.
        /// </summary>
        /// <returns>A filtered list of `EnvKoukanModel` items that have a valid `Dim3` value (i.e., `Dim3` < `BeamHelper.LengthMax`).</returns>
        private IEnumerable<EnvKoukanModel> GetFilteredDataList() =>
            _viewModel.DataList.Where(d => IsValidLength(d.Dim3.Value));
        /// <summary>
        /// Handles errors that may occur during the creation or interaction with the ComboBox. 
        /// If the exception is an `ArgumentException`, it logs a specific error message related to canvas issues.
        /// Otherwise, it logs a generic error message indicating that an error occurred while creating the `LengthComboBox`.
        /// </summary>
        /// <param name="ex">The exception that occurred during the ComboBox operation.</param>
        private void HandleComboBoxError(Exception ex)
        {
            Debug.WriteLine(ex is ArgumentException
                ? $"Canvas error: {ex.Message}"
                : $"Error creating LengthComboBox: {ex.Message}");
        }
        /// <summary>
        /// Creates and positions an "Add Beam" button (`addButton`) on the canvas at the specified `mousePosition`. 
        /// The button is positioned relative to the current mouse position and the height of the `lengthComboBox`.
        /// It also attaches a click event handler to the button (`AddBeamButton_Click`) and adds the button to the canvas.
        /// </summary>
        /// <param name="mousePosition">The mouse position on the canvas where the button will be placed.</param>
        private void CreateAddButton(Point mousePosition)
        {
            try
            {
                Canvas.SetLeft(addButton, mousePosition.X + 5);
                Canvas.SetTop(addButton, mousePosition.Y - 50 + lengthComboBox.Height + 5);

                addButton.Click += async (s, e) => await AddBeamButton_Click(s, e);
                BeamHelper._beamCanvas.Children.Add(addButton);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error adding beam: {ex.Message}");
                //MessageBox.Show("Failed to add a beam. Please try again.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        /// <summary>
        /// Creates and displays a delete button near the selected beam if it's marked as deletable.
        /// </summary>
        private void CreateDeleteButton(Point mousePosition)
        {
            try
            {
                if (!IsDeletable()) return;

                InitializeDeleteButton();
                PositionDeleteButton(mousePosition);
                RegisterDeleteEvent();
                AddDeleteButtonToCanvas();
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error creating delete button: {ex.Message}");
            }
        }
        /// <summary>
        /// Checks whether the currently selected beam can be deleted. 
        /// The method returns `true` if the selected beam's `Tag` property is not a boolean or if it is `true`.
        /// It returns `false` if the `Tag` property is set to `false`.
        /// </summary>
        /// <returns>A boolean indicating whether the selected beam is deletable (based on the `Tag` value).</returns>
        private bool IsDeletable()
        {
            return BeamHelper.selectedBeam.Tag is not bool tag || tag;
        }
        /// <summary>
        /// Initializes the delete button (`deleteButton`) with predefined properties:
        /// - The content of the button is set to "削除" (which means 'Delete' in Japanese).
        /// - The button width is set to 60, and the height is set to 30.
        /// </summary>
        private void InitializeDeleteButton()
        {
            deleteButton = new Button
            {
                Content = "削除",
                Width = 60,
                Height = 30
            };
        }
        /// <summary>
        /// Positions the delete button (`deleteButton`) on the canvas at the specified `mousePosition`.
        /// - Ensures the mouse position is valid (not NaN).
        /// - Dynamically calculates the top offset based on the current mouse position, the height of the `lengthComboBox`, 
        ///   and the `addButton` to ensure the delete button appears in the correct location without overlapping other UI elements.
        /// - Sets the position of the delete button on the canvas.
        /// </summary>
        /// <param name="mousePosition">The position where the delete button will be placed, based on the mouse cursor.</param>
        private void PositionDeleteButton(Point mousePosition)
        {
            try
            {
                // Ensure mouse position is valid (in case there is any unexpected behavior)
                if (double.IsNaN(mousePosition.X) || double.IsNaN(mousePosition.Y))
                {
                    throw new ArgumentException("Invalid mouse position.");
                }

                // Calculate the top offset dynamically, ensuring it doesn’t go off-screen
                double topOffset = mousePosition.Y - 50 + lengthComboBox.Height + addButton.Height + 10;

                // Set the delete button position on the canvas
                Canvas.SetLeft(deleteButton, mousePosition.X + 5);
                Canvas.SetTop(deleteButton, topOffset);
            }
            catch (ArgumentException ex)
            {
                // Handle specific argument issues, such as invalid mouse position
                Debug.WriteLine($"Error in PositionDeleteButton: {ex.Message}");
            }
            catch (Exception ex)
            {
                // Catch any other unforeseen errors
                Debug.WriteLine($"Unexpected error in PositionDeleteButton: {ex.Message}");
            }
        }
        /// <summary>
        /// Registers the `Click` event handler for the `deleteButton`. 
        /// When the delete button is clicked, the `DeleteButton_Click` method will be executed to handle the deletion of the selected beam.
        /// </summary>
        private void RegisterDeleteEvent()
        {
            deleteButton.Click += async (s, e) => DeleteButton_Click(s, e);
        }
        /// <summary>
        /// Adds the `deleteButton` to the canvas (`BeamHelper._beamCanvas`). 
        /// This makes the delete button visible and interactive on the user interface.
        /// </summary>
        private void AddDeleteButtonToCanvas()
        {
            BeamHelper._beamCanvas.Children.Add(deleteButton);
        }
        /// <summary>
        /// Handles the Add Beam button click.
        /// Creates a new beam with given parameters, updates its name, resets state,
        /// and triggers JSON export logic.
        /// </summary>
        private async Task AddBeamButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                if (!IsBeamSelected()) return;

                // Disable the entire canvas
                DisableCanvasInteraction();

                await MoveBeamsToLeftCompact(myTop);
                await CreateAndConfigureBeamAsync();
                await RemovePreviousUIElements();
                await UpdateBeamJson(sender, e);
                ReCreateBeams?.Invoke(sender, e);
                //BeamHelper.selectedBeam = null;
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error adding beam: {ex.Message}");
            }
            finally
            {
                // Enable the entire canvas again
                EnableCanvasInteraction();
            }
        }
        /// <summary>
        /// Checks if there is a selected beam in the canvas. 
        /// This method simply verifies whether `BeamHelper.selectedBeam` is not `null`.
        /// </summary>
        /// <returns>A boolean value indicating whether a beam is selected (`true` if selected, `false` otherwise).</returns>
        private bool IsBeamSelected() => BeamHelper.selectedBeam != null;
        /// <summary>
        /// Asynchronously creates a new beam on the canvas and configures its properties.
        /// - It first calculates the available space and width for the new beam based on the existing beams and layout.
        /// - Then, it calculates the left position and uses the `BeamHelper.CreateBeamAsync` method to create a new beam with specified dimensions and properties.
        /// - The beam is labeled "Potato" and marked as deletable.
        /// </summary>
        /// <returns>A task that represents the asynchronous creation and configuration of a new beam.</returns>
        private async Task CreateAndConfigureBeamAsync()
        {
            var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(0);

            double newWidth = Math.Min(gap * factor, BeamHelper.selectedBeam.Width);
            double leftPosition = BeamHelper.LengthMax * factor - newWidth;

            //string labelText = BeamHelper.ExtractBeamLabel(BeamHelper.Label);
            string label = BeamHelper.Label; //BeamHelper.FormatLabel(labelText, gap, selectedItemWidth);
            if (gap < selectedItemWidth)
            {
                string labelText = (string)Application.Current.Resources["str_sangi"];
                label = BeamHelper.FormatLabel(labelText, gap, selectedItemWidth);
            }
            await BeamHelper.CreateBeamAsync(
                id: BeamHelper.TargetBeamID,
                leftPosition: leftPosition,
                topPosition: BeamHelper.topPosition,
                width: newWidth,
                height: 20,
                factor: BeamHelper.Factor,
                label: label,
                deleteable: 1,
                insertToJson: true
            );

            BeamHelper.newBeam.Name = $"PotatoBeam_{BeamHelper.TargetBeamID}";
        }

        /// <summary>
        /// Moves all beams located at the specified `myTop` (Y position) to the right in a compact manner.
        /// - It loops through the beams at the specified top position, animates their movement to the right, and updates their position in both the UI and JSON.
        /// - The method ensures that the beams' positions are updated sequentially and smoothly with the specified animation duration.
        /// </summary>
        /// <param name="myTop">The Y position of the beams to be moved.</param>
        /// <param name="durationSeconds">The duration (in seconds) for each beam's animation.</param>
        /// <returns>A task representing the asynchronous operation to move the beams.</returns>
        private async Task MoveBeamsToRightCompact(double myTop, double durationSeconds = 0.3)
        {
            var beams = GetBeamsAtTop(myTop);
            if (beams.Count == 0) return;
            double nextRight = BeamHelper.LengthMax * BeamHelper.Factor;
            for (int i = beams.Count - 1; i >= 0; i--)
            {
                var beam = beams[i];
                newLeft = CalculateNewLeft(beam, nextRight);
                await UpdateBeamLabelPositionOnUIThread(beam);
                await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, durationSeconds);
                await UpdateBeamPositionAndJson(beam);
                nextRight = newLeft;
            }
        }
        /// <summary>
        /// Moves all beams located at the specified `myTop` (Y position) to the left in a compact manner.
        /// - Similar to `MoveBeamsToRightCompact`, but this method moves the beams to the left sequentially.
        /// - Each beam’s position is updated in the UI and JSON, and its animation is controlled by the specified duration.
        /// </summary>
        /// <param name="myTop">The Y position of the beams to be moved.</param>
        /// <param name="durationSeconds">The duration (in seconds) for each beam's animation.</param>
        /// <returns>A task representing the asynchronous operation to move the beams.</returns>
        private async Task MoveBeamsToLeftCompact(double myTop, double durationSeconds = 0.3)
        {
            var beams = GetBeamsAtTop(myTop);
            if (beams.Count == 0) return;

            // Initialize the position for the farthest left position (could be 0 or other initial value)
            double nextLeft = 0; // Or BeamHelper.LengthMax * BeamHelper.Factor, depending on your layout
            for (int i = 0; i < beams.Count; i++) // Loop through beams from the left side to the right side
            {
                var beam = beams[i];
                newLeft = CalculateNewLeft(beam, nextLeft); // Calculate new position based on the left
                await UpdateBeamLabelPositionOnUIThread(beam);
                await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, durationSeconds);
                await UpdateBeamPositionAndJson(beam);
                nextLeft = newLeft + beam.Width; // Update the nextLeft for the next beam's position
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
        }
        /// <summary>
        /// Retrieves all beams at a specific `myTop` (Y position) from the canvas. 
        /// - The method filters the beams by checking if their top position is approximately equal to `myTop`.
        /// - It sorts the beams based on their safe right position to determine the order of processing.
        /// </summary>
        /// <param name="myTop">The Y position to search for beams.</param>
        /// <returns>A list of `Rectangle` objects representing the beams at the specified Y position, ordered by their safe right position.</returns>
        private List<Rectangle> GetBeamsAtTop(double myTop)
        {
            return BeamHelper._beamCanvas.Children.OfType<Rectangle>()
                .Where(beam => Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
                .OrderBy(beam => BeamHelper.GetSafeRight(beam))
                .ToList();
        }
        /// <summary>
        /// Calculates the new left position for a beam, moving it towards the left side.
        /// - The method returns the `nextLeft` value as the new left position for the beam.
        /// </summary>
        /// <param name="beam">The beam whose position is being calculated.</param>
        /// <param name="nextLeft">The current left position, from which the beam will be moved.</param>
        /// <returns>The calculated new left position for the beam.</returns>
        private double CalculateNewLeft(Rectangle beam, double nextLeft)
        {
            return nextLeft;  // Calculate new position moving leftward
        }
        /// <summary>
        /// Ensures that the beam label's position is updated on the UI thread.
        /// - This method invokes `BeamHelper.UpdateBeamLabelPosition` on the UI thread to update the label position of a beam.
        /// </summary>
        /// <param name="beam">The beam whose label position is being updated.</param>
        /// <returns>A task representing the asynchronous operation to update the beam label.</returns>
        private async Task UpdateBeamLabelPositionOnUIThread(Rectangle beam)
        {
            // Ensure this runs on the UI thread
            Application.Current.Dispatcher.Invoke(() =>
            {
               BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
            });
        }
        /// <summary>
        /// Updates the beam's position and synchronizes the change with the backend JSON.
        /// - This method updates the visual position of the beam, handles any UI feedback, 
        ///   and then triggers the event to update the beam's data in JSON.
        /// </summary>
        /// <param name="beam">The beam whose position is being updated.</param>
        /// <returns>A task representing the asynchronous operation to update the beam's position and JSON data.</returns>
        private async Task UpdateBeamPositionAndJson(Rectangle beam)
        {
            ResetBeamVisualFeedback(beam);
            await RemovePreviousUIElements();
            var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
            await UpdateBeamToJsonAsync?.Invoke(this, args);
            await UpdateBeamJsonAsync(beam, null, null, null, newLeft); // update beam
        }
        /// <summary>
        /// Updates the selected beam's position on the canvas based on a new mouse position.
        /// - The method calculates the new left and top positions, ensuring the new position is constrained within the layout bounds.
        /// - It updates both the beam's visual position and its label position on the UI.
        /// </summary>
        /// <param name="position">The new position where the beam should be moved.</param>
        /// <returns>A task representing the asynchronous operation to update the beam's position and label on the canvas.</returns>
        private async Task UpdateBeamPosition(Point position)
        {
            newLeft = BeamHelper.CalculateNewLeftPosition(position);
            newTop = BeamHelper.initialTop;

            newLeft = BeamHelper.ApplyHorizontalConstraints(newLeft, BeamHelper.selectedBeam.Width, newTop);
            await BeamHelper.UpdateBeamPositionOnCanvas(newLeft, newTop);
            await BeamHelper.UpdateBeamLabelPosition(BeamHelper.selectedBeam, newLeft);
        }
        /// <summary>
        /// Handles the mouse move event to drag the selected beam, updating its position on the canvas and adjusting its label position.
        /// </summary>
        private async Task Beam_MouseMove(object sender, MouseEventArgs e)
        {
            try
            {
                if (!IsDraggingBeam(e)) return;

                Point position = GetMousePosition(e);
                UpdateBeamPosition(position);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error moving beam: {ex.Message}");
            }
        }
        /// <summary>
        /// Checks if the beam is being dragged by verifying if the left mouse button is pressed 
        /// and a beam is currently selected.
        /// </summary>
        /// <param name="e">The mouse event argument.</param>
        /// <returns>True if the left mouse button is pressed and a beam is selected, otherwise false.</returns>
        private bool IsDraggingBeam(MouseEventArgs e) =>
            e.LeftButton == MouseButtonState.Pressed && BeamHelper.selectedBeam != null;
        /// <summary>
        /// Gets the mouse position relative to the beam canvas.
        /// </summary>
        /// <param name="e">The mouse event argument.</param>
        /// <returns>The position of the mouse relative to the beam canvas.</returns>
        private Point GetMousePosition(MouseEventArgs e) =>
            e.GetPosition(BeamHelper._beamCanvas);
        /// <summary>
        /// Handles the selection change of the length combo box, updates the selected beam's width, and updates the JSON file.
        /// </summary>
        private async Task LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            try
            {
                if (!TryExtractSelection(sender, out var comboBox, out var selectedItem, out var beam)) return;

                // Disable interaction temporarily
                DisableCanvasInteraction();

                double selectedLength = selectedItem.Dim3 ?? 0;
                if (selectedLength > 0)
                {
                    double newWidth = selectedLength * BeamHelper.Factor;
                    string label = selectedItem.Title;

                    var beams = GetBeamsAtTop(myTop);

                    await ReserveSpaceForBeamResize(beams, BeamHelper.selectedBeam, newWidth);

                    UpdateBeamWidth(beam, selectedLength, newWidth);
                    UpdateBeamLabel(selectedLength, label);

                    await UpdateBeamJsonAsync(beam, newWidth, selectedLength, label);

                    await RemovePreviousUIElements();

                    await UpdateBeamJson(sender, e);

                    await RemoveComboBoxUI(comboBox);

                    ReCreateBeams?.Invoke(sender, e);
                }
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error updating JSON file: {ex.Message}");
            }
            finally
            {
                // Re-enable interaction after operation is complete
                EnableCanvasInteraction();
            }
        }
        /// <summary>
        /// Disables interactions with the beam canvas, showing a loading overlay and spinner 
        /// to indicate that the operation is in progress.
        /// </summary>
        public void DisableCanvasInteraction()
        {
            
            LoadingOverlay.Visibility = Visibility.Visible;
            LoadingSpinner.IsActive = true;

            if (beamCanvas != null)
            {
                beamCanvas.IsEnabled = false;
            }
        }
        /// <summary>
        /// Re-enables interactions with the beam canvas and hides the loading overlay and spinner.
        /// </summary>
        public void EnableCanvasInteraction()
        {
            LoadingOverlay.Visibility = Visibility.Collapsed;
            LoadingSpinner.IsActive = false;

            if (beamCanvas != null)
            {
                beamCanvas.IsEnabled = true;
            }
            
        }
        /// <summary>
        /// Reserves space for the resizing of a beam by aligning other beams sequentially 
        /// and ensuring there is enough space for the target beam.
        /// </summary>
        /// <param name="beams">The list of beams to consider for alignment.</param>
        /// <param name="targetBeam">The target beam to resize.</param>
        /// <param name="newWidth">The new width of the target beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        private async Task ReserveSpaceForBeamResize(List<Rectangle> beams, Rectangle targetBeam, double newWidth)
        {
            if (targetBeam == null) return;

            double canvasRight = BeamHelper.LengthMax * BeamHelper.Factor;
            double targetLeft = BeamHelper.GetSafeLeft(targetBeam);

            var leftBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) < targetLeft).ToList();
            var rightBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) > targetLeft).ToList();

            // Project functions
            Func<double, double, double> leftProject = (start, width) => start;
            Func<double, double, double> rightProject = (start, width) => start - width;

            double leftBoundary = await AlignBeamsSequentially(leftBeams, 0, leftProject, isLeftAligned: true);
            double rightBoundary = await AlignBeamsSequentially(rightBeams.OrderByDescending(BeamHelper.GetSafeLeft).ToList(), canvasRight, rightProject, isLeftAligned: false);

            double centeredLeft = leftBoundary + (rightBoundary - leftBoundary - newWidth) / 2;
            await MoveBeamTo(targetBeam, centeredLeft);
        }
        /// <summary>
        /// Aligns a list of beams sequentially by updating their positions based on the given start point 
        /// and projection function. The alignment can be left or right based on the parameter.
        /// </summary>
        /// <param name="beams">The list of beams to align.</param>
        /// <param name="startLeft">The starting position for alignment.</param>
        /// <param name="project">The projection function used to calculate new positions.</param>
        /// <param name="isLeftAligned">Indicates if the alignment should be left or right.</param>
        /// <returns>The final position after aligning all beams.</returns>
        private async Task<double> AlignBeamsSequentially(
            List<Rectangle> beams,
            double startLeft,
            Func<double, double, double> project,
            bool isLeftAligned)
        {
            foreach (var beam in beams)
            {
                double newLeft = project(startLeft, beam.Width);
                await MoveBeamTo(beam, newLeft);
                startLeft = isLeftAligned
                    ? newLeft + beam.Width
                    : newLeft;
            }

            return startLeft;
        }
        /// <summary>
        /// Moves a beam to the specified left position and updates its visual feedback.
        /// </summary>
        /// <param name="beam">The beam to move.</param>
        /// <param name="newLeft">The new left position for the beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        private async Task MoveBeamTo(Rectangle beam, double newLeft)
        {
            await BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
            await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, 0.3);
            ResetBeamVisualFeedback(beam);
            var updatedValues = new Dictionary<string, object> { { "LeftPosition", newLeft } };
            var conditions = new Dictionary<string, object> { { "Id", BeamHelper.GetBeamIdFromName(beam?.Name) } };
            await UpdateJsonFile(beam,updatedValues, conditions);
        }
        /// <summary>
        /// Tries to extract the selected item from the combo box and the currently selected beam.
        /// </summary>
        /// <param name="sender">The sender object (ComboBox).</param>
        /// <param name="comboBox">The extracted ComboBox object.</param>
        /// <param name="selectedItem">The extracted selected item from the ComboBox.</param>
        /// <param name="beam">The selected beam.</param>
        /// <returns>True if the extraction is successful, otherwise false.</returns>
        private bool TryExtractSelection(object sender, out ComboBox comboBox, out EnvKoukanModel selectedItem, out FrameworkElement beam)
        {
            comboBox = sender as ComboBox;
            selectedItem = comboBox?.SelectedItem as EnvKoukanModel;
            beam = BeamHelper.selectedBeam;

            return comboBox != null && selectedItem != null && beam != null;
        }
        /// <summary>
        /// Updates the width of the specified beam.
        /// </summary>
        /// <param name="beam">The beam to update.</param>
        /// <param name="length">The length used to calculate the new width.</param>
        /// <param name="width">The new width to set on the beam.</param>
        private void UpdateBeamWidth(FrameworkElement beam, double length, double width)
        {
            beam.Width = width;
        }
        /// <summary>
        /// Updates the beam data in the JSON file, including its width, label, and position.
        /// </summary>
        /// <param name="beam">The beam to update.</param>
        /// <param name="width">The new width to save.</param>
        /// <param name="selectedWidth">The selected width to save.</param>
        /// <param name="label">The label to save.</param>
        /// <param name="leftPosition">The new left position of the beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        private async Task UpdateBeamJsonAsync(
            FrameworkElement beam,
            double? width = null,
            double? selectedWidth = null,
            string label = null,
            double? leftPosition = null)
        {
            if (beam == null) return;

            var updatedValues = BuildUpdatedValues(width, selectedWidth, label, leftPosition);
            var conditions = BuildConditions(beam);

            await UpdateJsonFile(beam, updatedValues, conditions);
        }
        /// <summary>
        /// Builds the updated values dictionary for the JSON file based on the given parameters.
        /// </summary>
        /// <param name="width">The width of the beam.</param>
        /// <param name="selectedWidth">The selected width of the beam.</param>
        /// <param name="label">The label of the beam.</param>
        /// <param name="leftPosition">The left position of the beam.</param>
        /// <returns>A dictionary of updated values to save in the JSON file.</returns>
        private Dictionary<string, object> BuildUpdatedValues(
            double? width, double? selectedWidth, string label, double? leftPosition)
        {
            var values = new Dictionary<string, object>();

            if (width.HasValue && label != null && selectedWidth.HasValue)
            {
                values["Factor"] = BeamHelper.Factor;
                values["Width"] = width.Value;
                values["Label"] = label == (string)Application.Current.Resources["str_sangi"]
                    ? $"{label} {(selectedWidth.Value / 1000).ToString("F2")} m"
                    : $"{label}";
            }

            if (leftPosition.HasValue)
            {
                values["LeftPosition"] = leftPosition.Value;
            }


            return values;
        }
        /// <summary>
        /// Builds the conditions dictionary to identify the beam by its ID for the JSON file.
        /// </summary>
        /// <param name="beam">The beam for which the conditions are built.</param>
        /// <returns>A dictionary of conditions used to identify the beam in the JSON file.</returns>
        private Dictionary<string, object> BuildConditions(FrameworkElement beam)
        {
            int beamId = BeamHelper.GetBeamIdFromName(beam.Name);
            return new Dictionary<string, object> { { "Id", beamId } };
        }
        /// <summary>
        /// Removes the ComboBox UI elements from the beam canvas.
        /// </summary>
        /// <param name="comboBox">The ComboBox to remove from the canvas.</param>
        private async Task RemoveComboBoxUI(ComboBox comboBox)
        {
            if (BeamHelper._beamCanvas.Children.Contains(comboBox))
            {
                await BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox);
            }
        }
        /// <summary>
        /// Updates the label of the selected beam with the new length.
        /// </summary>
        private void UpdateBeamLabel(double selectedLength, string txtlabel)
        {
            if (BeamHelper.beamLabels.TryGetValue(BeamHelper.selectedBeam, out TextBlock label))
            {
                var binding = new Binding
                {
                    Source = selectedLength/1000,
                    StringFormat = txtlabel+" ({0:F2})m",
                    FallbackValue = txtlabel+" ({0:F2})m"
                };
                label.SetBinding(TextBlock.TextProperty, binding);
            }
        }
        /// <summary>
        /// Updates the JSON file with new values and conditions, then reloads the beam items asynchronously.
        /// </summary>
        private async Task UpdateJsonFile(FrameworkElement beam, Dictionary<string, object> updatedValues, Dictionary<string, object> conditions)
        {
            try
            {
                // Initialize the ViewModel and update the JSON with the provided values and conditions
                var viewModel = new EnvViewModel<EnvKoukanBeamModel>("KoukanBeam");
                await viewModel.UpdateJsonFileWithConditions(beam, updatedValues, conditions);
                
                // Reload beam items asynchronously
                BeamHelper.LoadBeamItemAsync<EnvKoukanBeamModel>();
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error updating JSON file: {ex.Message}");
            }
        }
        /// <summary>
        /// Handles the left mouse button release on a beam.
        /// Resets dragging state, restores beam color, updates JSON with new position,
        /// and triggers PNG export logic.
        /// </summary>
        /// <param name="sender">The beam (Rectangle) that was clicked.</param>
        /// <param name="e">Mouse button event arguments.</param>
        private async Task Beam_MouseUp(object sender, MouseButtonEventArgs e)
        {
            if (e.ChangedButton != MouseButton.Left) return;

            try
            {
                if (BeamHelper.isDragging)
                    StopDragging();

                if (sender is Rectangle beam)
                {
                    await HandleBeamReleaseAsync(beam);
                }
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error loading beam items: {ex.Message}");
            }
        }
        /// <summary>
        /// Stops the dragging process for the currently selected beam.
        /// - This method sets `BeamHelper.isDragging` to `false` and releases the mouse capture for the selected beam to stop tracking mouse movement.
        /// </summary>
        private void StopDragging()
        {
            BeamHelper.isDragging = false;
            BeamHelper.selectedBeam?.ReleaseMouseCapture();
        }
        /// <summary>
        /// Handles the actions to take when the user releases the mouse after dragging a beam.
        /// - This method resets the visual feedback for the beam, delays the reset process, and updates the beam's data in the JSON.
        /// - It also triggers the `UpdateBeamToJson` event to save the beam's updated state.
        /// </summary>
        /// <param name="beam">The `Rectangle` representing the beam that was being dragged.</param>
        /// <returns>A task representing the asynchronous operation to handle the beam release and update the beam data.</returns>
        private async Task HandleBeamReleaseAsync(Rectangle beam)
        {
            ResetBeamVisualFeedback(beam);
            await RemovePreviousUIElements();
            var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
            await UpdateBeamToJsonAsync?.Invoke(this, args);

            int beamId = BeamHelper.GetBeamIdFromName(BeamHelper.selectedBeam?.Name);
            await UpdateBeamJsonAsync(BeamHelper.selectedBeam, null, null, null, newLeft);
        }
        /// <summary>
        /// Resets the visual feedback for the beam after a drag operation.
        /// - This method changes the fill color of the beam back to `Brushes.Gray` to indicate that the drag operation has ended.
        /// </summary>
        /// <param name="beam">The `Rectangle` representing the beam whose visual feedback is being reset.</param>
        private void ResetBeamVisualFeedback(Rectangle beam)
        {
            beam.Fill = Brushes.Gray;
        }
        /// <summary>
        /// Handles the Delete Beam button click.
        /// Deletes the selected beam from the JSON and canvas, resets state, and updates the JSON output.
        /// </summary>
        private async Task DeleteButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                if (BeamHelper.selectedBeam == null) return;

                // Disable interaction temporarily
                DisableCanvasInteraction();


                var beamToDelete = new EnvKoukanBeamModel
                {
                    Id = BeamHelper.GetBeamIdFromName(BeamHelper.selectedBeam.Name)
                };

                viewModelBeam.RemoveDataFromJsonAsync(beamToDelete);
                BeamHelper.RemoveBeamFromCanvas(BeamHelper.selectedBeam);
                BeamHelper.selectedBeam = null;

                await RemovePreviousUIElements();
                await UpdateBeamJson(sender, e);
                await RemovePreviousUIElements();

                ReCreateBeams?.Invoke(sender, e);

            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error deleting beam: {ex.Message}");
            }
            finally
            {
                // Re-enable interaction after operation is complete
                EnableCanvasInteraction();
            }
        }
        /// <summary>
        /// Handles the mouse left button down event for selecting and starting the dragging of a beam.
        /// Sets initial conditions for beam movement, captures the mouse, and updates relevant data.
        /// </summary>
        private void Beam_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            try
            {
                RemovePreviousUIElements();
                HandleBeamSelection(sender, e);

                if (e.ButtonState == MouseButtonState.Pressed)
                    StoreInitialPositionData(sender, e);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error loading beam items: {ex.Message}");
            }
        }
        /// <summary>
        /// Asynchronously updates the beam's data in the backend JSON when an event is triggered.
        /// - This method creates a `BeamUpdateEventArgs` object with the event details and invokes the `UpdateBeamToJson` event.
        /// </summary>
        /// <param name="sender">The object that triggered the event.</param>
        /// <param name="e">The event arguments containing information about the event.</param>
        /// <returns>A task representing the asynchronous update of the beam's data in the JSON.</returns>
        private async Task UpdateBeamJson(object sender, RoutedEventArgs e)
        {
            var args = new BeamUpdateEventArgs(e.RoutedEvent, sender);
            await UpdateBeamToJsonAsync?.Invoke(this, args);
            await Dispatcher.Yield(DispatcherPriority.Background);
        }
        /// <summary>
        /// Removes the previous UI elements (such as buttons and combo boxes) from the canvas.
        /// - This method uses the `BeamHelper.RemoveItems` method to remove the specified UI elements (deleteButton, addButton, and lengthComboBox) from the canvas.
        /// </summary>
        /// <returns>A task representing the asynchronous operation to remove the UI elements.</returns>
        public async Task RemovePreviousUIElements()
        {
            await Dispatcher.Yield(DispatcherPriority.Background);
            await BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox);
            await Dispatcher.Yield(DispatcherPriority.Background);
        }
        /// <summary>
        /// Handles the selection of a beam when the user clicks on it.
        /// - This method sets the selected beam and updates the view model's width.
        /// - It also starts the dragging process for the selected beam.
        /// </summary>
        /// <param name="sender">The object that triggered the selection event (should be a `Rectangle` representing a beam).</param>
        /// <param name="e">The mouse button event containing the details of the click action.</param>
        private void HandleBeamSelection(object sender, MouseButtonEventArgs e)
        {
            if (sender is Rectangle beam)
            {
                BeamHelper.selectedBeam = beam;

                UpdateViewModelWidth(beam);
                StartDragging(beam, e);
            }
        }
        /// <summary>
        /// Updates the width of the view model to reflect the width of the selected beam.
        /// - This method retrieves the width of the selected beam and updates the `Width` property of the `EnvKoukanBeamModel` view model, if it exists.
        /// </summary>
        /// <param name="beam">The selected beam whose width is being updated in the view model.</param>
        private void UpdateViewModelWidth(Rectangle beam)
        {
            if (DataContext is EnvKoukanBeamModel viewModel)
                viewModel.Width = beam.ActualWidth;
        }
        /// <summary>
        /// Initiates the dragging process for the selected beam when it is clicked.
        /// - This method sets `BeamHelper.isDragging` to true, stores the initial mouse click position, and changes the beam's fill color to indicate it is being dragged.
        /// </summary>
        /// <param name="beam">The selected beam to be dragged.</param>
        /// <param name="e">The mouse button event that triggered the drag start.</param>
        private void StartDragging(Rectangle beam, MouseButtonEventArgs e)
        {
            BeamHelper.isDragging = true;
            BeamHelper.clickPosition = e.GetPosition(BeamHelper._beamCanvas);
            beam.CaptureMouse();
            beam.Fill = Brushes.LightBlue;
        }
        /// <summary>
        /// Stores the initial position data of the selected beam when the user starts dragging it.
        /// - This method calculates the offset between the mouse position and the beam's position on the canvas, and stores it in `BeamHelper.mouseOffset`.
        /// - It also stores the initial vertical position (`top`) of the beam for future reference during dragging.
        /// </summary>
        /// <param name="sender">The object that triggered the event (should be a `Rectangle` representing a beam).</param>
        /// <param name="e">The mouse button event that provides the initial mouse position for the drag operation.</param>
        private void StoreInitialPositionData(object sender, MouseButtonEventArgs e)
        {
            if (sender is Rectangle selectedBeam)
            {
                Point mousePosition = e.GetPosition(BeamHelper._beamCanvas);
                BeamHelper.mouseOffset = new Point(mousePosition.X - Canvas.GetLeft(selectedBeam), mousePosition.Y - Canvas.GetTop(selectedBeam));
                BeamHelper.initialTop = Canvas.GetTop(selectedBeam);  // Store initial vertical position
            }
        }
        public async Task AddBeamCanvasStaticElements(double? lengthMin, double? lengthMax, double factor)
        {
            if (BeamHelper._beamCanvas == null) return;

            double maxLabel = lengthMax.GetValueOrDefault() / 1000;
            double meanLabel = maxLabel / 2;
            double minLabel = lengthMin.GetValueOrDefault() / 1000;
            double minLabelLeft = lengthMin.GetValueOrDefault() * factor;

            AddSection("シングル", 0, 40, 120, 120, minLabel, meanLabel, maxLabel, minLabelLeft);
            AddSection("ダブル", 140, 170, 270, 270, minLabel, meanLabel, maxLabel, minLabelLeft);
        }

        private void AddSection(string label, double labelTop, double lineStartY, double lineEndY, double textTop,
                                double minLabel, double meanLabel, double maxLabel, double minLabelLeft)
        {
            var canvas = BeamHelper._beamCanvas;

            AddText(label, 16, Brushes.White, 5, labelTop, 1);

            AddDashedLine(0, lineStartY, 0, lineEndY, Brushes.White);
            AddDashedLine(300, lineStartY, 300, lineEndY, Brushes.White);
            AddDashedLine(600, lineStartY, 600, lineEndY, Brushes.White);
            AddDashedLine(minLabelLeft, lineStartY, minLabelLeft, lineEndY, Brushes.Yellow);

            AddDashedLine(0, lineEndY, 640, lineEndY, Brushes.White, new DoubleCollection { 4, 4 });

            AddText("0m", 13, Brushes.White, 0, textTop, 1);
            AddText($"{meanLabel:F2}m", 13, Brushes.White, 300, textTop, 1);
            AddText($"{maxLabel:F2}m", 13, Brushes.White, 600, textTop, 1);
            AddText($"{minLabel:F2}m", 13, Brushes.Yellow, minLabelLeft, textTop, minLabel);
        }

        private void AddText(string text, double fontSize, Brush color, double left, double top, double minLabel)
        {
            if (minLabel > 0)
            {
                var textBlock = new TextBlock
                {
                    Text = text,
                    FontSize = fontSize,
                    Foreground = color
                };
                BeamHelper._beamCanvas.Children.Add(textBlock);
                Canvas.SetLeft(textBlock, left);
                Canvas.SetTop(textBlock, top);
            }
        }

        private void AddDashedLine(double x1, double y1, double x2, double y2, Brush stroke,
                                   DoubleCollection? dashArray = null)
        {
            var line = new Line
            {
                X1 = x1,
                Y1 = y1,
                X2 = x2,
                Y2 = y2,
                Stroke = stroke,
                StrokeThickness = 1,
                StrokeDashArray = dashArray ?? new DoubleCollection { 2, 2 }
            };
            BeamHelper._beamCanvas.Children.Add(line);
        }


    }
}

```

## EnvKoukannokumiawaseView.xaml.cs
```csharp
using Fw.Data;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Collections.ObjectModel;
using System.Diagnostics;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using TextBox = System.Windows.Controls.TextBox;
using Application = System.Windows.Application;
using MessageBox = System.Windows.MessageBox;
using Binding = System.Windows.Data.Binding;
using Image = System.Windows.Controls.Image;
using System.Windows.Threading;
using System.Runtime.CompilerServices;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvKoukannokumiawaseView : System.Windows.Controls.UserControl
    {
        public List<EnvKoukanBeamModel> JsonItemsFilter;

        Uri baseUri = (Uri)Application.Current.Resources["BaseImageUri"];
        private EnvViewModel<EnvKoukannokumiawaseModel> viewModel;
        private EnvViewModel<EnvKoukanBeamModel> viewModelBeam;
        private EnvKutaiModel selectedItem;
        private readonly Dictionary<string, string> localizedStrings;
        TextBox Dim1TextBox;
        TextBox Dim2TextBox;
        private Dictionary<EnvKoukannokumiawaseModel, double> originalMinValues = new();
        private Dictionary<EnvKoukannokumiawaseModel, double> originalMaxValues = new();
        private bool _isValidatingCell = false;
        public EnvKoukannokumiawaseModel onSelectedItem;

        public EnvKoukannokumiawaseView(string title)
        {
            InitializeComponent();

            viewModel = new EnvViewModel<EnvKoukannokumiawaseModel>(title);
            viewModelBeam = new EnvViewModel<EnvKoukanBeamModel>("KoukanBeam");
            DataContext = viewModel;
            TableControl.viewModel = viewModel;
            TableControl.TitleLabel.Content = title;
            TableControl.AddButton.Visibility = Visibility.Collapsed;

            SetColumns();
            SubscribeToEvents();
            ConfigureCanvas();

            #region Load data to the table
            LoadDataToTable();
            #endregion
        }

        public async Task LoadBeamItemAsync()
        {
            var items = await viewModelBeam.GetJsonDataAsync<EnvKoukanBeamModel>();
            viewModelBeam.JsonItems = new ObservableCollection<EnvKoukanBeamModel>(items);
            await Dispatcher.Yield(DispatcherPriority.Background);
        }

        private void SetColumns()
        {
            Style centeredTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));
            Style centeredEditingTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBox));

            // Define DataGrid columns
            var columns = new List<DataGridColumn>
            {
                new DataGridTextColumn
                {
                    Header = "Id",
                    Binding = new Binding("Id") { Mode = BindingMode.OneWay },
                    Visibility = Visibility.Collapsed
                },
                new DataGridTemplateColumn
                {
                    Header = (string)Application.Current.Resources["str_nagasa_min"],
                    Width = 50,
                    CellTemplate = new DataTemplate
                    {
                        VisualTree = CreateLengthMinTextBlock()
                    },
                    CellEditingTemplate = new DataTemplate
                    {
                        VisualTree = CreateLengthMinEditableTextBox()
                    }
                },
                new DataGridTemplateColumn
                {
                    Header = (string)Application.Current.Resources["str_nagasa_max"],
                    Width = 50,
                    CellTemplate = new DataTemplate
                    {
                        VisualTree = CreateLengthMaxTextBlock()
                    },
                    CellEditingTemplate = new DataTemplate
                    {
                        VisualTree = CreateLengthMaxEditableTextBox()
                    }
                },
                new DataGridTemplateColumn
                {
                    Header = (string)Application.Current.Resources["str_koukansingle"],
                    Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                    CellTemplate = new DataTemplate
                    {
                        VisualTree = CreateImageVisualTree("KoukanSingle")
                    }
                },
                new DataGridTemplateColumn
                {
                    Header = (string)Application.Current.Resources["str_koukandouble"],
                    Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                    CellTemplate = new DataTemplate
                    {
                        VisualTree = CreateImageVisualTree("KoukanDouble")
                    }
                }

            };

            TableControl.RowHeight = 60;
            TableControl.NeedDeleteButton = false;
            TableControl.SetColumns(columns);

        }

        private FrameworkElementFactory CreateLengthMinTextBlock()
        {
            var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));
            textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding("LengthMinText"));
            textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);
            textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
            textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, System.Windows.HorizontalAlignment.Center);
            return textBlockFactory;
        }

        private FrameworkElementFactory CreateLengthMinEditableTextBox()
        {
            var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
            textBoxFactory.SetBinding(TextBox.TextProperty, new Binding("LengthMinText") { Mode = BindingMode.TwoWay });
            textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
            textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, System.Windows.HorizontalAlignment.Center);

            // 🔒 Bind IsReadOnly to LengthMin via converter
            var readOnlyBinding = new Binding("LengthMinText")
            {
                Converter = new LengthMinToReadOnlyConverter()
            };
            textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

            return textBoxFactory;
        }

        private FrameworkElementFactory CreateLengthMaxTextBlock()
        {
            var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));
            textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding("LengthMaxText"));
            textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);
            textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
            textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, System.Windows.HorizontalAlignment.Center);

            // Bind visibility
            var visibilityBinding = new Binding("LengthMaxText")
            {
                Converter = new LengthMaxToVisibilityConverter()
            };
            textBlockFactory.SetBinding(TextBlock.VisibilityProperty, visibilityBinding);


            return textBlockFactory;
        }

        private FrameworkElementFactory CreateLengthMaxEditableTextBox()
        {
            var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));

            // Bind Text property
            textBoxFactory.SetBinding(TextBox.TextProperty, new Binding("LengthMaxText") { Mode = BindingMode.TwoWay });

            // Align content
            textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
            textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, System.Windows.HorizontalAlignment.Center);

            // Bind IsReadOnly to LengthMax via converter
            var readOnlyBinding = new Binding("LengthMaxText")
            {
                Converter = new LengthMaxToReadOnlyConverter()
            };
            textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

            return textBoxFactory;
        }

        private FrameworkElementFactory CreateImageVisualTree(string target)
        {
            var imageFactory = new FrameworkElementFactory(typeof(Image));

            // Set the binding for Image Source property using the converter
            var binding = new Binding(target)
            {
                Mode = BindingMode.TwoWay,
                Converter = (IValueConverter)Application.Current.Resources["BlobToImageSourceConverter"]
            };
            imageFactory.SetBinding(Image.SourceProperty, binding);

            // Set Image properties like Width, Height, and Stretch
            imageFactory.SetValue(Image.WidthProperty, 250.0);
            imageFactory.SetValue(Image.HeightProperty, 250.0);
            imageFactory.SetValue(Image.StretchProperty, System.Windows.Media.Stretch.Uniform);

            return imageFactory;
        }
        private void ConfigureCanvas()
        {
            try
            {
                Canvas canvas = new Canvas();

                var textBoxSettings = new (string name, double left, double top)[]
                {
                    ("HontaisunpouMin", 320, 155),
                    ("HontaisunpouMax", 417, 155)
                };

                foreach (var (name, left, top) in textBoxSettings)
                {
                    var textBox = TableControl.CreateTextBox(name, left, top);
                    textBox.Width = 60;
                    switch (name)
                    {
                        case "HontaisunpouMin":
                            Dim1TextBox = textBox;
                            break;
                        case "HontaisunpouMax":
                            Dim2TextBox = textBox;
                            break;
                    }
                    canvas.Children.Add(textBox);
                }
                TableControl.CanvasContents = canvas;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error configuring the canvas: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }

        }
        private void SubscribeToEvents()
        {
            TableControl.DataGridMouseLeftButtonUp += async (s, e) => await TableControl_DataGridMouseLeftButtonUp(s, e);
            EnvKoukanBeamView.ReCreateBeams += async (s, e) => await ReCreateBeams(s, e);
            EnvKoukanBeamView.UpdateBeamToJsonAsync += async (s, e) => await SaveCanvaToJson(s, e);
			TableControl.DataGrid.CellEditEnding += async (s, e) => await DataGrid_CellEditEnding(s, e);
			TableControl.DataGrid.PreparingCellForEdit += DataGrid_PreparingCellForEdit;
            TableControl.UpdateBeamDataAfterEnter += async (s, e) => await UpdateBeamDataAfterEnter();

        }
        private void DataGrid_PreparingCellForEdit(object sender, DataGridPreparingCellForEditEventArgs e)
        {
            if (e.Row.Item is EnvKoukannokumiawaseModel row)
            {
                if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_min"])
                {
                    if (!originalMinValues.ContainsKey(row))
                        originalMinValues[row] = (double)row.LengthMin;
                }
                else if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_max"])
                {
                    if (!originalMaxValues.ContainsKey(row))
                        originalMaxValues[row] = (double)row.LengthMax;
                }
            }
        }

        /// <summary>
        /// Handles the cell edit ending event of the DataGrid.
        /// Validates input, updates data, and refreshes the canvas with a delay.
        /// </summary>
        public async Task DataGrid_CellEditEnding(object sender, DataGridCellEditEndingEventArgs e)
        {
            try
            {
                // Check if the selected item is of the expected type
                if (TableControl.DataGrid.SelectedItem is not EnvKoukannokumiawaseModel selectedItem)
                    return;

                if (_isValidatingCell) return; // 🔁 Prevent recursive validation loop

                if (e.Row.Item is EnvKoukannokumiawaseModel row)
                {
                    string header = e.Column.Header.ToString();

                    // Use visual tree to find the TextBox inside the editing element
                    //TextBox tb = ObjectsHelper.FindVisualChild<TextBox>(e.EditingElement ?? e.Column.GetCellContent(e.Row));

                    TextBox tb = null;

                    // Try direct cast first (for TextColumn)
                    if (e.EditingElement is TextBox directTb)
                    {
                        tb = directTb;
                    }
                    else
                    {
                        // Fallback: Search visually inside the editing element
                        var parent = e.EditingElement ?? e.Column.GetCellContent(e.Row);
                        tb = ObjectsHelper.FindVisualChild<TextBox>(parent);
                    }

                    if (tb == null || !double.TryParse(tb.Text, out double newValue))
                    {
                        _isValidatingCell = true;
                        e.Cancel = true;

                        RestoreInvalidParseValue(header, row);

                        //MessageBox.Show((string)Application.Current.Resources["str_value_must_be_positive"], (string)Application.Current.Resources["str_input_error"], MessageBoxButton.OK, MessageBoxImage.Warning);
                        return;
                    }

                    if (ValidateNagasaValue(header, row, newValue, out string errorMsg, out Action restoreAction))
                    {
                        _isValidatingCell = true;
                        e.Cancel = true;

                        RestoreInvalidValidation(restoreAction);

                        MessageBox.Show(errorMsg, (string)Application.Current.Resources["str_input_error"], MessageBoxButton.OK, MessageBoxImage.Warning);
                        return;
                    }

                    // Clear the original value cache
                    ClearCachedOriginalValues(row);
                }

                // Await the asynchronous update to the edited cell
                await TableControl.TableControl_EditDataGridCell<EnvKoukannokumiawaseModel>(e);

                
            }
            catch (Exception ex)
            {
                ObjectsHelper.ShowErrorMessage(ex);
            }
        }

        private async Task UpdateBeamDataAfterEnter()
        {
            // Update the canvas after edit completion and delay
            await Dispatcher.Yield(DispatcherPriority.Background);
            await LoadAndDrawBeamsAsync(onSelectedItem);
            await UpdateCanvas();
        }

        private void RestoreInvalidParseValue(string header, EnvKoukannokumiawaseModel row)
        {
            string minHeader = (string)Application.Current.Resources["str_nagasa_min"];
            string maxHeader = (string)Application.Current.Resources["str_nagasa_max"];

            Dispatcher.BeginInvoke(new Action(() =>
            {
                if (header == minHeader) row.LengthMin = originalMinValues[row];
                if (header == maxHeader) row.LengthMax = originalMaxValues[row];
                TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
                _isValidatingCell = false;
            }), DispatcherPriority.Background);
        }
        private void RestoreInvalidValidation(Action restoreAction)
        {
            Dispatcher.BeginInvoke(new Action(() =>
            {
                restoreAction?.Invoke();
                TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
                _isValidatingCell = false;
            }), DispatcherPriority.Background);
        }
        private bool ValidateNagasaValue(string header, EnvKoukannokumiawaseModel row, double newValue,
                                 out string errorMsg, out Action restoreAction)
        {
            string minHeader = (string)Application.Current.Resources["str_nagasa_min"];
            string maxHeader = (string)Application.Current.Resources["str_nagasa_max"];

            errorMsg = null;
            restoreAction = null;

            // Check for invalid values (NaN, Infinity, <= 0, or non-integer)
            bool IsInvalid(double val) => double.IsNaN(val) || double.IsInfinity(val) || val <= 0 || val % 1 != 0;

            if (IsInvalid(newValue))
            {
                errorMsg = (string)Application.Current.Resources["str_positive_required"];
                restoreAction = () => { }; // No restore needed here, just prevent the update
                return true;
            }

            if (header == minHeader && newValue > row.LengthMax)
            {
                errorMsg = (string)Application.Current.Resources["str_min_exceeds_max"];
                restoreAction = () => row.LengthMin = originalMinValues[row];
                return true;
            }

            if (header == maxHeader && newValue < row.LengthMin)
            {
                errorMsg = (string)Application.Current.Resources["str_max_less_than_min"];
                restoreAction = () => row.LengthMax = originalMaxValues[row];
                return true;
            }

            return false;
        }
        private void ClearCachedOriginalValues(EnvKoukannokumiawaseModel row)
        {
            originalMinValues.Remove(row);
            originalMaxValues.Remove(row);
        }

        private async Task ReCreateBeams(object sender, RoutedEventArgs e)
        {
            try
            {
                await LoadAndDrawBeamsAsync(onSelectedItem);
            }
            catch (Exception ex)
            {
                System.Diagnostics.Debug.WriteLine($"[Beam Load Error] {ex.Message}\n{ex.StackTrace}");
            }
        }

        private async Task TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
        {
            onSelectedItem = null;
            if (TableControl.DataGrid.SelectedItem is not EnvKoukannokumiawaseModel _selectedItem)
                return;

            Beam.RemovePreviousUIElements();

            await Dispatcher.Yield(DispatcherPriority.Background);
            
            onSelectedItem = _selectedItem;

            try
            {
                await BeamHelper._clickLock.WaitAsync();
                await LoadAndDrawBeamsAsync(_selectedItem);
            }
            catch (Exception ex)
            {
                System.Diagnostics.Debug.WriteLine($"[Beam Load Error] {ex.Message}\n{ex.StackTrace}");
                MessageBox.Show("ビームデータの読み込み中にエラーが発生しました。", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            finally
            {
                BeamHelper._clickLock.Release();
            }
        }

        // 🛠️ Shared extracted method
        private async Task LoadAndDrawBeamsAsync(EnvKoukannokumiawaseModel _selectedItem)
        {
            if (_selectedItem == null) return;

            Beam.DisableCanvasInteraction();

            if (_selectedItem.Id == double.Parse(AppDbConfig.MaxBeamId))
            {
                _selectedItem.LengthMaxText = _selectedItem.LengthMinText;
                _selectedItem.LengthMax = _selectedItem.LengthMin;
            }

            var factor = 600 / _selectedItem.LengthMax;
            _selectedItem.Factor = (double)factor;
            BeamHelper.Factor = (double)factor;

            Beam.Visibility = Visibility.Visible;
            DataContext = _selectedItem;

            await BeamHelper.ClearAllBeams();
            await BeamHelper.ClearExistingBeams(Beam.beamCanvas);
            await Beam.AddBeamCanvasStaticElements(_selectedItem.LengthMin,_selectedItem.LengthMax, _selectedItem.Factor);

            InitializeBeamHelper(_selectedItem);
            await LoadBeamItemAsync();
            var data = GetBeamDataByGroupId(_selectedItem.Id);
            await Dispatcher.Yield(DispatcherPriority.Background);
            await DrawAllBeams(data);

            //reset back the maxLength for the last item
            if (_selectedItem.Id == 24)
            {
                _selectedItem.LengthMaxText = AppDbConfig.MaxBeamLengthText;
                _selectedItem.LengthMax = AppDbConfig.MaxBeamLength;
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
            Beam.EnableCanvasInteraction();
        }

        /// <summary>
        /// Initializes shared beam values like GroupId, LengthMax, LengthMin, and scaling Factor.
        /// </summary>
        /// <param name="selectedItem">Selected item from the DataGrid</param>
        /// <summary>
        /// Sets up global BeamHelper values based on the selected item.
        /// </summary>
        private void InitializeBeamHelper(EnvKoukannokumiawaseModel selectedItem)
        {
            BeamHelper.GroupID = selectedItem.Id;
            BeamHelper.LengthMax = double.Parse(selectedItem.LengthMaxText);
            BeamHelper.LengthMin = double.Parse(selectedItem.LengthMinText);
        }

        /// <summary>
        /// Retrieves all beam items from viewModelBeam that match the provided GroupId.
        /// </summary>
        /// <param name="groupId">Group ID to filter data</param>
        /// <returns>List of matching beam items</returns>
        private List<EnvKoukanBeamModel> GetBeamDataByGroupId(long groupId)
        {
            return viewModelBeam?.JsonItems?
                .Where(item => item.GroupId == groupId)
                .ToList() ?? new List<EnvKoukanBeamModel>();
        }

        /// <summary>
        /// Draws all beam items using Beam.CreateBeam and updates partition scale once.
        /// </summary>
        /// <param name="data">List of beam data</param>
        private async Task DrawAllBeams(List<EnvKoukanBeamModel> data)
        {
            

            foreach (var row in data)
            {
                if (row.Factor == 0) continue; // Prevent division by zero

                var width = row.Width;
                if (row.Factor!= BeamHelper.Factor)
                {
                    width = row.Width / row.Factor * BeamHelper.Factor;
                    
                }
                await Beam.CreateBeam(
                    row.Id,
                    row.LeftPosition,
                    row.TopPosition,
                    width,
                    BeamHelper.Factor,
                    row.Label,
                    row.Deleteable
                );
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
            Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);
        }
        private void UpdateJsonFile(Dictionary<string, object> updatedValues, Dictionary<string, object> conditions)
        {
            try
            {
                viewModel.UpdateJsonFileWithBlob(BeamHelper.selectedBeam, updatedValues, conditions);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error loading beam items: {ex.Message}");
                //MessageBox.Show("Failed to load beam items.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        private async Task SaveCanvaToJson(object sender, BeamUpdateEventArgs e)
        {
            await UpdateCanvas();
        }

        private async Task UpdateCanvas()
        {
            if (!IsCanvasValid())
            {
                // MessageBox.Show("Canvas is not rendered yet.");
                return;
            }

            // Get Canvas dimensions
            var (canvasWidth, canvasHeight, halfHeight) = GetCanvasDimensions();

            // Render the upper and lower halves of the Canvas
            var upperHalfBitmap = RenderCanvasHalf(0, 0.5, canvasWidth, halfHeight);
            var lowerHalfBitmap = RenderCanvasHalf(0.5, 0.5, canvasWidth, halfHeight);

            try
            {
                // Convert bitmaps to byte arrays
                byte[] upperHalfImageData = ConvertBitmapToByteArray(upperHalfBitmap);
                byte[] lowerHalfImageData = ConvertBitmapToByteArray(lowerHalfBitmap);

                // Create and update database
                await UpdateDatabase(upperHalfImageData, lowerHalfImageData);

                TableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
            }
            catch (IOException ex)
            {
                MessageBox.Show($"An error occurred while converting the image: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"An unexpected error occurred: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }

        private bool IsCanvasValid()
        {
            // Ensure the Canvas has been rendered and has valid dimensions
            return Beam.beamCanvas.ActualWidth > 0 && Beam.beamCanvas.ActualHeight > 0;
        }

        private (int canvasWidth, int canvasHeight, int halfHeight) GetCanvasDimensions()
        {
            int canvasWidth = (int)Beam.beamCanvas.ActualWidth;
            int canvasHeight = (int)Beam.beamCanvas.ActualHeight;
            return (canvasWidth, canvasHeight, canvasHeight / 2);
        }

        private RenderTargetBitmap RenderCanvasHalf(double viewboxTop, double viewboxBottom, int canvasWidth, int halfHeight)
        {
            var bitmap = new RenderTargetBitmap(canvasWidth, halfHeight, 96, 96, PixelFormats.Pbgra32);
            DrawingVisual visual = new DrawingVisual();
            using (DrawingContext dc = visual.RenderOpen())
            {
                dc.DrawRectangle(
                    new VisualBrush(Beam.beamCanvas)
                    {
                        Viewbox = new Rect(0, viewboxTop, 1, viewboxBottom), // Define the portion of canvas to render
                        ViewboxUnits = BrushMappingMode.RelativeToBoundingBox
                    },
                    null,
                    new Rect(0, 0, canvasWidth, halfHeight));
            }
            bitmap.Render(visual);
            return bitmap;
        }

        private async Task UpdateDatabase(byte[] upperHalfImageData, byte[] lowerHalfImageData)
        {
            Blob upperBlob = new Blob(upperHalfImageData);
            Blob lowerBlob = new Blob(lowerHalfImageData);

            var updatedValues = new Dictionary<string, object>
            {
                { "KoukanSingle", upperBlob },
                { "KoukanDouble", lowerBlob }
            };
                    var conditions = new Dictionary<string, object>
            {
                { "Id", BeamHelper.GroupID }
            };

            UpdateJsonFile(updatedValues, conditions);
        }


        // Helper method to convert Bitmap to byte[]
        private byte[] ConvertBitmapToByteArray(RenderTargetBitmap bitmap)
        {
            PngBitmapEncoder encoder = new PngBitmapEncoder();
            encoder.Frames.Add(BitmapFrame.Create(bitmap));

            using (MemoryStream memoryStream = new MemoryStream())
            {
                encoder.Save(memoryStream);
                return memoryStream.ToArray();
            }
        }

        #region Load data to the table
        private async Task LoadDataToTable()
        {
            try
            {
                await Task.Run(() =>
                {
                    Application.Current.Dispatcher.Invoke(() =>
                    {
                        TableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
                    });
                });
                //await LoadBeamItemAsync();
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error loading data to table: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        #endregion
    }
}



```