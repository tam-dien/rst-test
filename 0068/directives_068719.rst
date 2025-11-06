.. file-id: 68719
.. generated: 2025-11-06T03:45:14.316167Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_32.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_32.png
    :align: left
    :width: 120px

    Test only.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_37.png
    :align: center
    :width: 120px

    Demo figure.
.. figure:: /images/fig_88.png
    :align: center
    :width: 120px

    Performance case.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 5

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 480px

.. separator: 9

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_65.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. note::

    Fusce nec tellus sed augue semper porta.
