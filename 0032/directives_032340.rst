.. file-id: 32340
.. generated: 2025-11-06T03:45:06.915666Z

Directive Stress Suite
======================

.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: yaml

    key: value
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_17.png
    :align: left
    :width: 480px

    Performance case.

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_72.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/fig_26.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_50.png
    :align: center
    :width: 480px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 75%
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. image:: /images/example_9.png
    :alt: diagram
    :align: left
    :width: 75%
.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 240px
.. figure:: /images/fig_48.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_48.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 6

.. code-block:: python

    print('hello')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
