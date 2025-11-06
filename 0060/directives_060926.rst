.. file-id: 60926
.. generated: 2025-11-06T03:45:12.430006Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_69.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. figure:: /images/fig_89.png
    :align: right
    :width: 120px

    Test only.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_91.png
    :align: center
    :width: 240px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_22.png
    :align: left
    :width: 50%

    Sample caption.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_90.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: text

    console.log("hello")

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 480px
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 7

.. figure:: /images/fig_64.png
    :align: left
    :width: 240px
