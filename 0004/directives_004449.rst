.. file-id: 4449
.. generated: 2025-11-06T03:45:01.770963Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Curabitur sodales ligula in libero.

.. separator: 1

.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_51.png
    :align: right
    :width: 50%

    Test only.

.. separator: 5

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_85.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 75%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_66.png
    :align: right
    :width: 480px

    Performance case.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_56.png
    :align: right
    :width: 120px

    Sample caption.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/fig_62.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 1

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_99.png
    :align: left
    :width: 120px

    Demo figure.

.. separator: 4

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 50%
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
