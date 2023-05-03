> ## 1. Create a script you want to create custom inspector for
>
> ![image](https://user-images.githubusercontent.com/26690821/235864528-d1a14939-92c5-49bf-ab13-4293b897c13d.png)

> ## 2. Create a new editor script which inherits from `Varneon.VUdon.Editors.Editor.InspectorBase`
>
> ![image](https://user-images.githubusercontent.com/26690821/235866997-074a7b03-493c-4fa9-9ae8-2819bd47aa55.png)

> ## 3. Implement all abstract `InspectorBase` properties
>
> ![image](https://user-images.githubusercontent.com/26690821/235867106-25183781-df87-4858-87c4-514f7dd8254d.png)

> ## 4. Provide a new header for the inspector
> ## A) Utilize the provided `InspectorHeaderBuilder`
> ![image](https://user-images.githubusercontent.com/26690821/235868080-5cd80736-35d1-4ab2-9d8e-17d13b94c408.png)
> ## B) Create a new header manually
> ![image](https://user-images.githubusercontent.com/26690821/235868882-e8fcb29c-f688-4eaf-8011-a4f73c293876.png)

## Done!
You should now have a basic inspector that looks like this:

![image](https://user-images.githubusercontent.com/26690821/235869355-cf9a8934-c4ab-41c2-a61c-053f4d1ce5d8.png)