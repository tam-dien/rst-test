.. file-id: 9726
.. generated: 2025-11-06T03:45:02.732326Z

Directive Stress Suite
======================

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_77.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 240px
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_98.png
    :align: center
    :width: 75%

    Sample caption.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_60.png
    :align: center
    :width: 50%

    Demo figure.

.. separator: 5

.. code-block:: bash

    echo hello

.. separator: 2

.. figure:: /images/fig_75.png
    :align: left
    :width: 50%

    Test only.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_99.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 240px
.. figure:: /images/fig_38.png
    :align: left
    :width: 120px

    Sample caption.
.. figure:: /images/fig_61.png
    :align: right
    :width: 240px

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_68.png
    :align: center
    :width: 120px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops
