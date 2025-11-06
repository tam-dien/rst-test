.. file-id: 29477
.. generated: 2025-11-06T03:45:06.314844Z

Directive Stress Suite
======================

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_79.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 120px
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 75%
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_87.png
    :align: left
    :width: 240px

    Performance case.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/fig_27.png
    :align: right
    :width: 480px

    Sample caption.
.. figure:: /images/fig_44.png
    :align: left
    :width: 480px

    Performance case.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 75%
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: icon
    :align: left
