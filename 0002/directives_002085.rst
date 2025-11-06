.. file-id: 2085
.. generated: 2025-11-06T03:45:01.383316Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. figure:: /images/fig_32.png
    :align: left
    :width: 480px

    Sample caption.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 75%
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_50.png
    :align: center
    :width: 240px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_81.png
    :align: right
    :width: 120px

    Performance case.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. figure:: /images/fig_71.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_36.png
    :align: right
    :width: 75%
