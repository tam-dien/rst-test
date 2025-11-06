.. file-id: 27233
.. generated: 2025-11-06T03:45:05.916761Z

Directive Stress Suite
======================

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 50%
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 240px

.. separator: 10

.. figure:: /images/fig_54.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_31.png
    :align: right
    :width: 50%

    Performance case.
.. code-block:: python

    print('hello')

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 120px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 120px
.. code-block:: python

    print('hello')
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. code-block:: python

    print('hello')

.. separator: 6

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value
.. figure:: /images/fig_54.png
    :align: right
    :width: 50%

    Sample caption.
