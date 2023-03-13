# Jupyter

WORK IN PROGRESS

There are several ways to access Jupyter, all slightly different.  If you use [notebook](https://pypi.org/project/notebook), or if you use Visual Studio Code you could use the [Microsoft Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter&ssr=false#overview).

At the top of the file you need to use a `%matplotlib` magic command with one of the following options: `inline`, `notebook`, `widget`.

Which options can be used in which environments, and their features, are summarised below:

| `%matplotlib` | Jupyter | Visual Code | Colab | animation | 3D rotation/zoom | 
| ------------- | ------- | ----------- | ----- | --------- | ---------------- |
| `inline`      | ✔️      |  ✔️         | ✔️   |           |         |
| `notebook`    | ✔️      |             |  ✔️  | ✔️        | ✔️     |
| `widget`      | ✔️      |  ✔️         |   ✔️ | ✔️        | ✔️     |

## inline
```
%matplotlib inline
import matplotlib.pyplot as plt
from spatialmath.base import *

trplot(transl(1,2,3))
trplot(transl(2,3,4))
```
![image](https://user-images.githubusercontent.com/11801682/221472758-b5581d8f-9c3f-4de5-9631-9cdffd5f7327.png)

Multiple plots within a cell are added to the figure. The resulting graphic in the notebook is a static PNG image, which cannot be rotated or zoomed.

There is an implicit `plt.show()` at the end of the cell.  The plot is rendered and displayed at that point.  The plot is immutable and cannot be changed.  Even if you saved references to the figure number or `Axes` it cannot be changed.

## notebook

```
%matplotlib notebook
import matplotlib.pyplot as plt
from spatialmath.base import *

trplot(transl(1,2,3))
trplot(transl(2,3,4))
```
<img width="657" alt="Screenshot 2023-02-27 at 2 21 43 pm" src="https://user-images.githubusercontent.com/11801682/221473734-ecd6e64c-1917-4dd4-ae99-f4cfd0457618.png">

Multiple plots within a cell are added to the figure. The resulting graphic can be rotated or zoomed using the mouse.  

While the figure is active or _on_ (the power switch icon), any figures created in subsequent cells are added to that figure.  If the figure is turned _off_, then new figures will be added to a new figure which starts in the _on_ state.

This mode is [not supported for Visual Studio](https://github.com/microsoft/vscode-jupyter/issues/4056).

## widget
```
%matplotlib widget
```
<img width="657" alt="Screenshot 2023-02-27 at 2 31 56 pm" src="https://user-images.githubusercontent.com/11801682/221474869-772a5dca-9d1b-4af5-bc6c-fee777d43d1f.png">

`widget` is a synonym for `ipympl` and the package `ipympl` must be installed.  This backend provides much smoother and more performant axes rotation and zooming than `notebook`.  The `ipympl` package also supports a rich set of user interface components like sliders and radio buttons.

The programming model is quite different to `inline` in that figures are mutable and can be updated in later cells.  This means that if you want a new figure it must be created explicitly using something like `plt.figure()`

## Animation

If the code to be executed is 

```
tranimate(transl(1,2,3))
```
then, except for the `inline` case, it will be animated inside the notebook figure and the axes can be rotated and zoomed manually at the same time.  The animation runs just once, and the cell has to be re-executed to re-run the animation.

For the `inline` case we can render the animation to an HTML5/Javascript fragment 

```
html = tranimate(transl(1,2,3), movie=True)
from IPython.core.display import HTML
HTML(html)
```
and then display it.  
<img width="676" alt="Screenshot 2023-02-27 at 3 01 20 pm" src="https://user-images.githubusercontent.com/11801682/221478393-d7181833-6a2f-494d-93d4-53f5a5babce7.png">

## Miscellaneous

### matplotlib options
To see all the options use
```
%matplotlib --list
```

### matplotlib backend switching

Switching between graphical modes should depend only the `%matplotlib` magic command but in practice switching is not so reliable.  Occasionally the Jupyter kernel may need to be restarted.

A cell can create multiple figures, and you can use figure and axis handles to control which one is drawn into.  Once the cell has stopped executing the figures are _closed off_, and can no longer be added to.


# Colab

The `inline` and `widget` modes work as described above.  For `widget` you must first do this

```
!pip install ipympl
%matplotlib widget
from google.colab import output
output.enable_custom_widget_manager()
```