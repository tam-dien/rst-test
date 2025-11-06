.. file-id: 38539
.. generated: 2025-11-06T03:45:08.016534Z

Directive Stress Suite
======================

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_98.png
    :align: right
    :width: 480px

    Sample caption.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_36.png
    :align: right
    :width: 120px

    Demo figure.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_55.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_72.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px

.. separator: 2

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 120px
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
