.. file-id: 21267
.. generated: 2025-11-06T03:45:04.842171Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_29.png
    :align: right
    :width: 240px

    Test only.

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. figure:: /images/fig_91.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: bash

    echo hello
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 480px

.. separator: 8

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 480px
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 120px
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 1

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_18.png
    :align: right
    :width: 75%

    Test only.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 120px
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. XXX::
    option1: value
