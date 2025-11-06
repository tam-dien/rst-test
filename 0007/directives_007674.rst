.. file-id: 7674
.. generated: 2025-11-06T03:45:02.353420Z

Directive Stress Suite
======================

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. code-block:: yaml

    key: value
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 75%
.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 75%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_94.png
    :align: center
    :width: 75%

    Performance case.
.. figure:: /images/fig_47.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.

.. separator: 10

.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_76.png
    :align: right
    :width: 480px

    Sample caption.

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_44.png
    :align: left
    :width: 240px

    Performance case.
.. code-block:: python

    print('hello')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. figure:: /images/fig_93.png
    :align: center
    :width: 240px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. image:: /images/example_7.png
