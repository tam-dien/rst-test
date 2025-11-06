.. file-id: 42410
.. generated: 2025-11-06T03:45:08.722268Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_25.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 4

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. note::

    Curabitur sodales ligula in libero.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_28.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_87.png
    :align: center
    :width: 75%

    Sample caption.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_25.png
    :align: left
    :width: 240px

    Performance case.
.. code-block:: bash

    echo hello
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. code-block:: bash

    echo hello
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 240px
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 480px
.. code-block:: json

    { "k": "v" }
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 240px
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 480px
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_8.png
