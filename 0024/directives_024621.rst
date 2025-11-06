.. file-id: 24621
.. generated: 2025-11-06T03:45:05.420556Z

Directive Stress Suite
======================

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_17.png
    :align: center
    :width: 50%

    Sample caption.

.. separator: 9

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 9

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/fig_52.png
    :align: right
    :width: 120px

    Sample caption.
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. figure:: /images/fig_69.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_68.png
    :align: left
    :width: 75%

    Sample caption.

.. separator: 6

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. code-block:: python

    print('hello')
.. admonition:: Note

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust
