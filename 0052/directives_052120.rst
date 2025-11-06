.. file-id: 52120
.. generated: 2025-11-06T03:45:10.477407Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 3

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 10

.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_13.png
    :align: center
    :width: 75%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.

.. separator: 8

.. admonition:: Important

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_44.png
    :align: center
    :width: 480px

    Sample caption.
.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_77.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_25.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: /images/x.png
