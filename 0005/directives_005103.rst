.. file-id: 5103
.. generated: 2025-11-06T03:45:01.888888Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 2

.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: bash

    echo hello
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: yaml

    key: value

.. separator: 7

.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value

.. separator: 4

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 120px
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%
.. code-block:: yaml

    key: value
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_14.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_55.png
    :align: right
    :width: 480px

    Test only.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_19.png
    :align: center
    :width: 50%

    Demo figure.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_19.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_31.png
    :align: left
    :width: 240px

    Test only.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 480px

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_57.png
    :align: center
    :width: 75%

    Sample caption.
