اگر اشکال هندسی را کلاس اصلی در نظر بگیریم می توان یک سری کلاس جزئی تر مانند کلاس اشکال دو بعدی و سه بعدی را با استفاده از ارث بری در نظر گرفت که در کلاس اشکال دو بعدی یک سری مفاهیم در تمام اشکال مشترک است مانند محیط ؛ پس ما یک عملکرد به اسم محیط در این کلاس تعریف می کنیم.
(در اینجا اشکال یک کلاس Abstract است که شامل یک متد انتزاعی با نام   display   است. (
حال از کلاس اصلی اشکال دو بعدی ارث بری کرده و کلاس های ریزتری مانند دایره و مستطیل را ایجاد می کنیم. ( در subclasses  در متود display   از تابع super   برای دسترسی به متود کلاس بالاتر استفاده شده است.)
حال با مفهوم چندریختی می توانیم فرمول محاسبه محیط در این کلاس ها را دقیق تر کنیم .
 در قسمت اشکال دو بعدی، دایره، مثلث و سایر اشکال بخشی از  اشکال دو بعدی در نظر گرفته شده و از Composition استفاده شده است.
در قسمت اشکال سه بعدی، استوانه، کره و سایر اشکال مستقل از اشکال سه بعدی در نظر گرفته شده اند و از Aggregation  استفاده شده.


Welcome to the tamrin1 wiki!

If we consider geometric shapes as the main class, we can consider a series of more detailed classes such as the class of two-dimensional and three-dimensional shapes using inheritance, which in the class of two-dimensional shapes has a series of concepts common to all shapes, such as the perimeter; So we define a function named Perimeter in this class.
(shapes is an Abstract class that contains an abstract method named display.)
Now we inherit from the main class of two-dimensional shapes and create smaller classes such as circle and rectangle. (In subclasses, in the display method, the super function is used to access the higher class method.)
And the same for three-dimensional shapes.
Now, with the concept of polymorphism, we can make the formula for calculating the perimeter in these classes more accurate.
In the section of two-dimensional shapes, circles, triangles and other shapes are considered part of two-dimensional shapes and Composition is used.
In the 3D shapes section, cylinders, spheres and other shapes are considered independent of 3D shapes and Aggregation is used.