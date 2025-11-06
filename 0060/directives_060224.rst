.. file-id: 60224
.. generated: 2025-11-06T03:45:12.242857Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 75%
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 240px
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 7

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. figure:: /images/fig_31.png
    :align: left
    :width: 240px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: yaml

    key: value
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_83.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 5

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_64.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
