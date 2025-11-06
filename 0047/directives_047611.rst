.. file-id: 47611
.. generated: 2025-11-06T03:45:09.687585Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_94.png
    :align: right
    :width: 480px

    Sample caption.
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 50%
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')

.. separator: 10

.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 480px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. figure:: /images/fig_38.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 1

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello
.. figure:: /images/fig_13.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::
