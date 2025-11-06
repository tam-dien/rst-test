.. file-id: 22504
.. generated: 2025-11-06T03:45:05.043881Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: text

    console.log("hello")
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Curabitur sodales ligula in libero.

.. separator: 8

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_75.png
    :align: left
    :width: 480px

    Demo figure.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. code-block:: yaml

    key: value
.. figure:: /images/fig_47.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_84.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_31.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_30.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_79.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. code-block:: python

    print('hello')

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_55.png
    :align: left
    :width: 50%

    Sample caption.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. figure:: /images/fig_22.png
