.. file-id: 68510
.. generated: 2025-11-06T03:45:14.271623Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }
.. code-block:: yaml

    key: value
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 50%
.. note::

    Fusce nec tellus sed augue semper porta.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_19.png
    :align: left
    :width: 480px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_65.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_60.png
    :align: center
    :width: 480px

    Demo figure.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_39.png
    :align: center
    :width: 240px

    Sample caption.

.. separator: 9

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_33.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml
