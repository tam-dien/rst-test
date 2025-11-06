.. file-id: 14785
.. generated: 2025-11-06T03:45:03.629679Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")

.. separator: 10

.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 240px
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_41.png
    :align: center
    :width: 50%

    Sample caption.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_24.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_64.png
    :align: center
    :width: 120px

    Test only.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 50%
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_20.png
    :align: right
    :width: 120px

    Caption with *emphasis*.

.. separator: 4

.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 8

.. code-block:: json

    { "k": "v" }

.. separator: 7

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning
