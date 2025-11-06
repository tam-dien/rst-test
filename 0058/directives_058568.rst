.. file-id: 58568
.. generated: 2025-11-06T03:45:11.821740Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_74.png
    :align: center
    :width: 480px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. figure:: /images/fig_91.png
    :align: left
    :width: 75%

    Demo figure.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_36.png
    :align: left
    :width: 240px

    Caption with *emphasis*.

.. separator: 3

.. admonition:: Important

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 6

.. code-block:: yaml

    key: value
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 8

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_15.png
    :align: left
    :width: 75%

    Test only.
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 75%
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. figure:: /images/x.png
