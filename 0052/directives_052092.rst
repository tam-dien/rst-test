.. file-id: 52092
.. generated: 2025-11-06T03:45:10.472863Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_71.png
    :align: left
    :width: 240px

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 7

.. figure:: /images/fig_52.png
    :align: right
    :width: 240px

    Test only.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_40.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 50%
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 480px
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 480px
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: python

    print('hello')
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_59.png
    :align: left
    :width: 120px

    Demo figure.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 3

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_98.png
    :align: right
    :width: 50%

    Caption with *emphasis*.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 120px

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 480px

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 9

.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_3.png
