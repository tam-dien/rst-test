.. file-id: 53730
.. generated: 2025-11-06T03:45:10.748378Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')

.. separator: 10

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 9

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_18.png
    :align: center
    :width: 240px

    Performance case.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 480px
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_38.png
    :align: center
    :width: 240px

    Demo figure.
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_26.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_39.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 120px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_10.png
    :align: right
    :width: 50%

    Test only.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 50%
.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 240px
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 7

.. figure:: /images/fig_23.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_35.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 4

.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
